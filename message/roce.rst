.. index:: RoCE: RDMA over Converged Ethernet
.. index:: IPU: Infrastructure Processing Unit
.. index:: DCQCN: Datacenter Quantized Congestion Notification
.. index:: CNP: Congestion Notification Packet

.. _sec-15-5:

|Message|.5 Optimizing Ethernet for RDMA
------------------------------------------

The adoption of RDMA as the preferred transport protocol for HPC
workloads initially happened on InfiniBand, which is a self-contained
networking technology, developed in parallel with (but distinct from)
the Internet architecture.  InfiniBand achieved the desired
performance because it (1) off-loaded the transport protocol logic to
the NIC (HCA), thereby bypassing the overhead of the OS-hosted TCP/IP
protocol stack; and (2) augmented packet switches with the queue
management logic needed to avoid the buffering delays and packet loss
associated with best-effort forwarding.

But the Internet did not stop evolving in 1999. For example, it is now
commonplace for Ethernet adaptors to support per-application
transmit/receive packet queues, making it possible to get messages
into and out of user space without any OS involvement. There have also
been many "SmartNIC" products over the years that offload various
aspects of TCP/IP to the NIC, with today's *Infrastructure Processing
Units (IPUs)* replacing traditional NICs as the preferred technology
for connecting servers to datacenter networks.  The first InfiniBand
advantage no longer holds, although it is perfectly legitimate to
argue that TCP's reliable byte-stream is not the right abstraction for
RDMA. This bears some similarity to the argument we made above that
QUIC is better suited to RPC traffic than TCP.

.. sidebar:: SmartNICs and IPUs

   *InfiniBand has long claimed the advantage of avoiding software
   overheads by pushing functionality into the NIC (the HCA in the
   terminology of InfiniBand), but the question of what functionality
   belongs on the host and what belongs in the NIC is longstanding,
   dating back to the late 1980s. There have been different answers
   (and different rationales for those answers) over time, but one
   common thread is that these NICs have been programmable rather than
   fixed-function. Highly programmable NICs came to be known as
   SmartNICs.*

   *For example, there were efforts to move TCP/IP onto the NIC in the
   1990s, but the value of offloading TCP/IP was not sufficient to
   change practices in the Internet at large; it was limited to special use
   cases, and eventually fell by the wayside as general-purpose
   processors continued to get faster. Another thread of work focused
   on optimizing the data path in a protocol-neutral way, for example,
   by directly copying packets into and out of application memory
   (avoiding a copy into and out of kernel memory). This technique has
   proven especially powerful as servers now host multiple VMs, each
   of which now interacts with a "virtual NIC" running on the NIC.*

   *Today, Infrastructure Processing Units (IPUs) is a term applied to
   programmable engines that are commonly found on the NICs in
   datacenters. There is an economic argument in favor of offloading
   "infrastructure" functions from the server to the NIC, leaving all
   server cycles available for paying customers (i.e., tenant
   workloads). Such infrastructure functions include virtual
   switching, so that the NIC can provide isolation among tenant networks
   as described in :ref:`Section 9.4 <sec-9-4>`. Today's multi-tenant cloud
   datacenters depend on virtual switches to support the networking
   needs of applications running in the cloud, making virtual
   switches, and IPUs, an important part of the
   Internet's end-to-end story.*

The main advantage InfiniBand continues to enjoy is its ability to
avoid the performance hit of congestion in an Ethernet-based
packet-switched network. It does this with two mechanisms.  First, it
implements per-hop flow control: an upstream node (either an end-host
or a switch) is not allowed to transmit a packet to a downstream node
(host or switch) unless the downstream node has issued a "credit"
saying it has buffer space to hold that packet. Credits are logically
equivalent to TCP advertising an open flow control window (see
:ref:`Section 12.4.2 <sec-12-4-2>`), the main difference being TCP does flow
control on an end-to-end basis, whereas InfiniBand does it on a
per-hop basis.

The second mechanism is support for multiple "virtual lanes", with
each switch supporting a separate queue for each lane. Flow control
credits are issued on a per-lane basis (ensuring each queue avoids
having to drop a packet), and the set of queues are serviced in
priority order.  InfiniBand defines 16 lanes, and hence, 16 priority
queues. Each end-to-end connection is assigned to one of the lanes
according to the QoS parameters associated with that connection.  This
is an indirect way of making a per-connection reservation (the
weighted fair queuing algorithm described in :ref:`Chapter 8 <ch-8>` would
be more direct), but it does provide more isolation between user flows
than the single FIFO queue in a standard Ethernet switch.

There are two related limitations to this approach. The first is that
InfiniBand networks are limited in scale. You cannot make the kinds of
guarantees InfiniBand makes when you are trying to connect billions of
edge devices. They do scale to support modest-sized datacenters (e.g.,
10-20k nodes), but fall short of hyperscaler sizes. Cost is
InfiniBand's second limitation, which is related to the fact that,
unlike Ethernet, InfiniBand is not a commodity solution; it is both
proprietary and purpose-built for the RDMA use case.

This is where the continued evolution of Internet technology again
provides an answer. It is possible to augment an Ethernet switch with
Internet-based alternatives to InfiniBand's flow control and packet
scheduling algorithm. They are not identical mechanisms, but do result
in rough equivalency. This realization has led to an effort called
*Converged Ethernet (CE)*, which has resulted in two versions of a
standard known as *RoCE: RDMA over Converged Ethernet*.

The first version, *RoCE.v1* encapsulates InfiniBand packets in
Ethernet packets. In this case, the network is limited to an L2
broadcast domain. The second version, *RoCE.v2*, encapsulates
InfiniBand packets in UDP datagrams, meaning the full routing
capability of IP can be leveraged to interconnect nodes. Datacenters
typically interconnect racks of servers at the IP layer, so we focus
on v2 in the following. :numref:`Figure %s <fig-ib-encapsulate>` shows
the RoCE.v2 packet format. Note that native InfiniBand packets also
have network and link layer headers, but they are not needed in RoCE.v2
since IP subsumes the packet-delivery function; only InfiniBand's
transport header, plus the message payload, needs to be encapsulated.

.. _fig-ib-encapsulate:
.. figure:: message/figures/ib-encapsulate.png
   :width: 500px
   :align: center

   The InfiniBand transport header and payload are encapsulated in a
   UDP datagram.

The approach to augmenting Ethernet so it better emulates InfiniBand
has two main parts. The first is to replicate InfiniBand's flow
control mechanism by adding support for Priority Flow Control to
Ethernet switches. This has been standardized as IEEE 802.1Qbb.  The
second is to take advantage of the existing Explicit Congestion
Notification (ECN) mechanism described in :ref:`Chapter 8 <ch-8>`. This is
appealing for cloud providers because their datacenters already
leverage ECN in support of TCP congestion control.  The two mechanisms
work in concert, with ECN pacing the source host as a first response
to congestion, and PFC serving as a fallback.

Note that this is all still an active area of research, with the
following papers giving some insight into the issues being studied.
We draw particular attention to the first paper, by Zhu and
colleagues, which spells out an approach that is in wide use today.
The algorithm, known as *DCQCN (Datacenter Quantized Congestion
Notification)*, is similar to the DCTCP algorithm described in :ref:`Section
13.4.1 <sec-13-4-1>`, but adapted to be rate-based rather than window-based.
(Recall that TCP is window-based, so all congestion-induced
adjustments are to the congestion window, which then indirectly
impacts the sending rate.) DCQCN still uses the same
additive-increase, multiplicative-decrease heuristic as TCP, so that
part of the algorithm is the same. The main difference is in the
details of how the receiver notifies the sender that it needs to slow
down. (Recall that the actual ``CE`` notice is in the IP packet that
arrives at the receiver; we need a transport protocol mechanism to
relay that information back to the sender.)

For DCTCP, the TCP receiver "echoes" every notification back to the
sender by setting the ``ECE`` bit in the TCP header. The sender adapts
the window size for each ``ECE`` it sees, and tells the receiver it
has done so by sending a ``CWR`` notice back. For DCQCN, RoCE.v2
defines an analogous transport-level notice, denoted ``CNP``
*(Congestion Notice Packet)*, but the DCQCN receiver limits the rate
at which it sends ``CNP`` notices back to the sender. Instead of
sending a ``CNP`` for every ``CE`` notification that arrives, it sends
no more than one ``CNP`` every 50 μs.\ [#]_ This setting is an
engineering choice designed to reduce overhead, where the important
point is that the sender knows to adjust its sending rate in proportion
to the rate at which ``CNP`` notices arrive (or don't arrive).

.. [#] The fact that the DCQCN receiver thins out the feedback information
         explains the "Quantized" qualifier in the name.

.. admonition:: Further Reading

   Y. Zhu et al. `Congestion Control for Large-Scale RDMA
   Deployments <https://dl.acm.org/doi/10.1145/2829988.2787484>`__.
   ACM SIGCOMM '15 Symposium, August 2015.

   C. Gao et al. `RDMA over Commodity Ethernet at Scale
   <https://dl.acm.org/doi/10.1145/2934872.2934908>`__.
   ACM SIGCOMM '16 Symposium, August 2016.

   Q. Li et al. `RDMA over Heterogeneous NICS
   <https://www.usenix.org/system/files/osdi23-li-qiang.pdf>`__.
   Usenix OSDI '23 Symposium, July 2023.

   A. Singhvi et al. `Falcon: A Reliable, Low Latency Hardware
   Transport <https://dl.acm.org/doi/10.1145/3718958.3754353>`__.
   ACM SIGCOMM '25 Symposium, August 2025.

.. _fig-soft-roce:
.. figure:: message/figures/soft-roce.png
   :width: 200px
   :align: center

   Software configuration of a RoCE-capable edge server, with the
   InfiniBand transport layer implemented in software and running in
   user space (as part of the application).

Finally, there is the question of where the RDMA transport function is
implemented for RoCE: (1) in hardware on the NIC, or (2) in software
running on the host. There are multiple commercial NICs that support
RoCE, with the RDMA functionality implemented there. We note,
however, that a software implementation is a standard part of the
Linux kernel, so that is an option for experimenting with RDMA. This
configuration is shown in :numref:`Figure %s <fig-soft-roce>`.


