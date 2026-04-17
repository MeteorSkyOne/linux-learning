# Socket Send Mechanism in Linux

This note explains how a socket is handled when userspace calls `send()` or `sendto()`, and how the kernel finally delivers the packet toward its target.

The focus is the outbound IPv4 path in this kernel tree. The key idea is simple:

1. Userspace writes to a file descriptor.
2. The kernel resolves that descriptor to a socket object.
3. The socket dispatches to the protocol implementation (`TCP`, `UDP`, etc.).
4. The protocol builds one or more `sk_buff` packets.
5. IP routing chooses the next hop.
6. The neighbour layer resolves the L2 destination (for example via ARP).
7. The packet is queued to the device for transmission.

## 1. The objects involved

At the VFS layer, a socket starts as a normal file descriptor, but the kernel maps it into networking objects:

```c
// include/linux/net.h:116-128
struct socket {
	socket_state		state;
	short			type;
	unsigned long		flags;
	struct file		*file;
	struct sock		*sk;
	const struct proto_ops	*ops;
	struct socket_wq	wq;
};
```

`struct socket` is the BSD socket wrapper. The real protocol state lives in `struct sock`, which stores fields such as state, bound addresses, peer addresses, queues, timers, and protocol operations.

```c
// net/socket.c:595-600
struct socket *sock_from_file(struct file *file)
{
	if (likely(file->f_op == &socket_file_ops))
		return file->private_data;
	return NULL;
}
```

So the first important translation is:

```text
fd -> struct file -> struct socket -> struct sock
```

That is how the kernel gets from a userspace integer FD to the transport-layer socket state.

## 2. Syscall entry: `send()` and `sendto()`

The generic send path starts in `net/socket.c`:

```c
// net/socket.c:2236-2271
int __sys_sendto(int fd, void __user *buff, size_t len, unsigned int flags,
		 struct sockaddr __user *addr, int addr_len)
{
	struct socket *sock;
	struct sockaddr_storage address;
	struct msghdr msg;

	import_ubuf(ITER_SOURCE, buff, len, &msg.msg_iter);
	...
	sock = sock_from_file(fd_file(f));
	...
	if (addr) {
		move_addr_to_kernel(addr, addr_len, &address);
		msg.msg_name = (struct sockaddr *)&address;
		msg.msg_namelen = addr_len;
	}
	...
	return __sock_sendmsg(sock, &msg);
}
```

What happens here:

- The userspace buffer is imported into an iterator (`msg.msg_iter`).
- The file descriptor is resolved to `struct socket`.
- If the caller used `sendto()`, the destination address is copied into kernel memory.
- Control is passed to `__sock_sendmsg()`.

Then the socket layer applies security hooks and dispatches to the socket's send operation:

```c
// net/socket.c:802-807
static int __sock_sendmsg(struct socket *sock, struct msghdr *msg)
{
	int err = security_socket_sendmsg(sock, msg, msg_data_left(msg));
	return err ?: sock_sendmsg_nosec(sock, msg);
}
```

## 3. Protocol dispatch: generic socket layer -> TCP or UDP

For IPv4 sockets, `inet_sendmsg()` selects the protocol-specific sender:

```c
// net/ipv4/af_inet.c:858-866
int inet_sendmsg(struct socket *sock, struct msghdr *msg, size_t size)
{
	struct sock *sk = sock->sk;

	if (unlikely(inet_send_prepare(sk)))
		return -EAGAIN;

	return INDIRECT_CALL_2(sk->sk_prot->sendmsg, tcp_sendmsg, udp_sendmsg,
			       sk, msg, size);
}
```

This is where the path forks:

- `UDP` uses `udp_sendmsg()`
- `TCP` uses `tcp_sendmsg()`

The rest of the mechanism depends on the protocol semantics.

## 4. UDP path: choose target, build one datagram, send it

UDP is message-oriented, so each send can carry an explicit destination. In `udp_sendmsg()`:

```c
// net/ipv4/udp.c:1326-1347
if (usin) {
	daddr = usin->sin_addr.s_addr;
	dport = usin->sin_port;
	if (dport == 0)
		return -EINVAL;
} else {
	if (sk->sk_state != TCP_ESTABLISHED)
		return -EDESTADDRREQ;
	daddr = inet->inet_daddr;
	dport = inet->inet_dport;
	connected = 1;
}
```

This answers "how is the target chosen?":

- If the caller used `sendto()`, the target comes from `msg_name`.
- If the UDP socket was previously `connect()`ed, the target is already stored in `inet->inet_daddr` and `inet->inet_dport`.
- If neither is true, the kernel cannot know where to send the packet and returns `-EDESTADDRREQ`.

After that, UDP performs route lookup:

```c
// net/ipv4/udp.c:1444-1452
flowi4_init_output(fl4, ipc.oif, ipc.sockc.mark,
		   ipc.tos & INET_DSCP_MASK, scope,
		   sk->sk_protocol, flow_flags, faddr, saddr,
		   dport, inet->inet_sport, sk_uid(sk));

rt = ip_route_output_flow(net, fl4, sk);
```

The route result is important: Linux does not send "directly to the final host" at L2. It first decides the next hop from the routing table. If the destination is remote, the target at the Ethernet layer is usually the gateway, not the final IP peer.

Once routing succeeds, UDP builds an `skb`, fills the UDP header, and passes it into the IP layer:

```c
// net/ipv4/udp.c:1480-1485, 1133-1136, 1195
skb = ip_make_skb(sk, fl4, getfrag, msg, ulen,
		  sizeof(struct udphdr), &ipc, &rt, &cork, msg->msg_flags);
...
uh->source = inet->inet_sport;
uh->dest = fl4->fl4_dport;
uh->len = htons(len);
...
err = ip_send_skb(sock_net(sk), skb);
```

So for UDP, "handle and send to target" really means:

```text
target sockaddr -> route lookup -> build UDP datagram -> hand to IP
```

## 5. TCP path: queue stream data first, then transmit packets

TCP is stream-oriented, so the send call is not "one syscall equals one packet". Instead, `tcp_sendmsg_locked()` copies application data into the TCP write queue and transmits when flow control and congestion control allow it.

```c
// net/ipv4/tcp.c:1248-1253, 1269-1281
while (msg_data_left(msg)) {
	skb = tcp_write_queue_tail(sk);
	if (skb)
		copy = size_goal - skb->len;
	...
	skb = tcp_stream_alloc_skb(sk, sk->sk_allocation, first_skb);
	...
	tcp_skb_entail(sk, skb);
	copy = size_goal;
}
```

At the end of the send loop, TCP triggers push logic:

```c
// net/ipv4/tcp.c:1425-1429
if (copied) {
	tcp_tx_timestamp(sk, &sockc);
	tcp_push(sk, flags, mss_now, tp->nonagle, size_goal);
}
```

Then `tcp_write_xmit()` decides which queued `skb`s can actually leave, based on pacing, congestion window, receive window, Nagle, segmentation, and memory constraints:

```c
// net/ipv4/tcp_output.c:2995-3001, 3011-3018, 3064
while ((skb = tcp_send_head(sk))) {
	...
	cwnd_quota = tcp_cwnd_test(tp);
	if (!cwnd_quota)
		break;
	...
	if (unlikely(tcp_transmit_skb(sk, skb, 1, gfp)))
		break;
}
```

That is the main difference from UDP:

- UDP sends a datagram immediately.
- TCP first appends bytes into the stream send queue, then emits segments when transport rules permit it.

### Where does TCP keep the target?

For a connected TCP socket, the peer is stored during `connect()`:

```c
// net/ipv4/tcp_ipv4.c:292-323
inet->inet_dport = usin->sin_port;
sk_daddr_set(sk, daddr);
...
sk->sk_gso_type = SKB_GSO_TCPV4;
sk_setup_caps(sk, &rt->dst);
```

So later `send()` calls usually do not provide a destination address. TCP reuses the peer and route state already attached to the socket.

When TCP is finally ready to transmit, it constructs the TCP header and hands the packet to IP:

```c
// net/ipv4/tcp_output.c:1607-1609, 1693-1695
th->source = inet->inet_sport;
th->dest   = inet->inet_dport;
th->seq    = htonl(tcb->seq);
...
err = INDIRECT_CALL_INET(icsk->icsk_af_ops->queue_xmit,
			 inet6_csk_xmit, ip_queue_xmit,
			 sk, skb, &inet->cork.fl);
```

## 6. IP layer: route, Netfilter hooks, next-hop output

For TCP, `ip_queue_xmit()` makes sure the packet has a route and builds the IPv4 header:

```c
// net/ipv4/ip_output.c:485-496, 507-518, 534
rt = dst_rtable(__sk_dst_check(sk, 0));
if (!rt) {
	inet_sk_init_flowi4(inet, fl4);
	rt = ip_route_output_flow(net, fl4, sk);
	...
}
...
skb_push(skb, sizeof(struct iphdr) + ...);
iph->ttl      = ip_select_ttl(inet, &rt->dst);
iph->protocol = sk->sk_protocol;
ip_copy_addrs(iph, fl4);
...
res = ip_local_out(net, sk, skb);
```

`ip_local_out()` runs the `LOCAL_OUT` Netfilter hook and then calls `dst_output()`:

```c
// net/ipv4/ip_output.c:120-131
return nf_hook(NFPROTO_IPV4, NF_INET_LOCAL_OUT,
	       net, sk, skb, NULL, skb_dst_dev(skb),
	       dst_output);
...
if (likely(err == 1))
	err = dst_output(net, sk, skb);
```

So packet transmission is not just "build header and send". The packet can still be observed, modified, redirected, or dropped by firewall/NAT/output hooks.

## 7. Neighbour resolution: convert IP next hop into an L2 target

After routing and post-routing output, the kernel reaches `ip_finish_output2()`:

```c
// net/ipv4/ip_output.c:230-237
neigh = ip_neigh_for_gw(rt, skb, &is_v6gw);
if (!IS_ERR(neigh)) {
	sock_confirm_neigh(skb, neigh);
	res = neigh_output(neigh, skb, is_v6gw);
	return res;
}
```

This is the transition from L3 to L2:

- The route says which next hop should be used.
- The neighbour subsystem resolves that next hop into a link-layer address.
- On Ethernet, this usually means ARP for IPv4.

If the MAC address is not known yet, the neighbour code can trigger ARP and hold the packet temporarily. When resolution is ready, `neigh_resolve_output()` builds the link-layer header and queues the packet to the device:

```c
// net/core/neighbour.c:1604-1620
if (!neigh_event_send(neigh, skb)) {
	...
	err = dev_hard_header(skb, dev, ntohs(skb->protocol),
			      neigh->ha, NULL, skb->len);
	if (err >= 0)
		rc = dev_queue_xmit(skb);
}
```

This is where "send to target" becomes concrete at L2:

- IP target decides the route.
- Route decides the next hop.
- Neighbour entry decides the destination MAC.
- Device queue sends the frame.

## 8. Final transmit: qdisc and driver

`dev_queue_xmit()` is the generic handoff into the device transmit path:

```c
// net/core/dev.c:4760-4819
int __dev_queue_xmit(struct sk_buff *skb, struct net_device *sb_dev)
{
	struct net_device *dev = skb->dev;
	...
	txq = netdev_core_pick_tx(dev, skb, sb_dev);
	q = rcu_dereference_bh(txq->qdisc);
	...
	if (q->enqueue) {
		rc = __dev_xmit_skb(skb, q, dev, txq);
		goto out;
	}
```

From here the packet enters:

- the selected TX queue
- the qdisc scheduler if one exists
- the NIC driver's `ndo_start_xmit()` path
- the hardware ring buffer

At that point the kernel networking stack has finished its part. The NIC and the physical network take over.

## 9. End-to-end summary

For `UDP sendto()`:

```text
userspace sendto()
  -> __sys_sendto()
  -> __sock_sendmsg()
  -> inet_sendmsg()
  -> udp_sendmsg()
  -> ip_route_output_flow()
  -> ip_make_skb() / udp_send_skb()
  -> ip_send_skb() / ip_local_out()
  -> ip_finish_output2()
  -> neigh_output() / ARP if needed
  -> dev_queue_xmit()
  -> NIC driver
```

For `TCP send()`:

```text
userspace send()
  -> __sys_sendto()
  -> __sock_sendmsg()
  -> inet_sendmsg()
  -> tcp_sendmsg()
  -> queue bytes into TCP write queue
  -> tcp_push() / tcp_write_xmit()
  -> tcp_transmit_skb()
  -> ip_queue_xmit()
  -> ip_local_out()
  -> ip_finish_output2()
  -> neigh_output() / ARP if needed
  -> dev_queue_xmit()
  -> NIC driver
```

## 10. The core mechanism in one sentence

A Linux socket send operation does not jump directly from application buffer to NIC. It moves through layered objects and responsibilities:

```text
FD lookup -> socket object -> protocol send path -> skb creation
-> routing decision -> neighbour/L2 resolution -> device queue -> driver
```

That layering is why the kernel can support very different semantics with the same top-level API: UDP picks a destination per datagram, TCP reuses connection state and schedules stream segments, but both eventually converge on the same `skb -> route -> neighbour -> dev_queue_xmit()` transmission pipeline.
