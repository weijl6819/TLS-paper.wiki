Network Intrusion Detection: Evasion,
Traffic Normalization, and End-to-End Protocol Semantics


通常绕过NIDS的三种方式：
	1. The NIDS may lack complete analysis for the full range of behavior allowed by a particular protocol.分析可能不够全面，利用没有分析到的点进行绕过。
	2. Without detailed knowledge of the victim end-system’s protocol implementation, the NIDS may be unable to determine how the victim will treat a given sequence of packets if different implementations interpret the same stream of packets in different ways. Unfortunately, Internet protocol specifications do not always accurately specify the complete behavior of protocols, especially for rare or exceptional conditions. In addition, different operating systems and applications implement different subsets of the protocols.
	3. Without detailed knowledge of the network topology between the NIDS and the victim end-system, the NIDS may be unable to determine whether a given packet will even be seen by the end-system.利用网络路径，设置TTL，使得部分包到达目的主机，从而达到绕过的目的。

##Other approaches:
1. Use host-based IDS: 运行检测系统在每一台终端主机上，而不是被动控制网络连接。这种方式放弃了对大的网络进行入侵检测，it loses the great advantage of being able to provide monitoring for an entire site cheaply, by deploying only a few monitors to watch key network links。
2. Understand the details of the intranet：这种方式有两个难点->i. 对于一个相当大的站点，如何构造这个数据库；ii. 如何使用这些数据库（涉及到操作系统的兼容和应用层的运行）。
3. Bifurcating analysis：在某些情况下会采用交叉分析，如果NIDS不知道端系统可能应用于输入分组的两种可能的解释中的哪一种，则其将用于该连接的分析上下文分割成多个线程， 每个线程给一个可能的解释，然后分别分析每个上下文。   这只在解释数量较少的情况下能够很好的工作，不管包的数量多少。。。这种分析方式存在问题，如果每一个有歧义的分组都开一个新的进程，攻击者可以通过发送分组流，使得NDIS的检测呈现指数爆炸，急剧消耗掉NDIS的资源。

## Normalization Tradeoffs
1. Normalization vs. protection: 标准化器就像是“线路中的凸起块”，既能执行标准化，也能够执行防火墙的功能。（NIDS检测到攻击时，可以通过规范器来防范已知的攻击）。
2. End-to-end semantic: 尽可能让标准化器保存端到端的良好的语句，清除misbehaving semantic。对于一些“没办法正确”的语句，通常会有一个明确的归一化应用。（如果两个ip分片的副本到达，具有相同的offset，但是数据不同，丢掉任何的片段或者整个数据包都不会引起特定连接出错，明显，这样是不对的）；有些包根据协议规范是正确的，但是也会引起NIDS的歧义（有的TTL较小，NIDS不能确认是不是这个包能不能到达目的地，-> 增加TTL？-> 很可能造成环，另外也会影响到traceroute这种类型的诊断）。类似的规范化，都存在一些毛病，但还不至于影响到端到端的语义，所以一般各个站点根据自己的需要来做权衡比较合适。
3. Impact on end-to-end performance：一些组织会对具有歧义性的语句做修改，但是这样会影响到这些协议被标准化的效率。（具体影响程度根据环境不同各有不同）
4. Stateholding：NIDS必须持有状态信息以理解传入的上下文信息。（状态攻击，stateholding attack，攻击者创建导致NIDS实例化的流量，当这种状态超过了NIDS的应对能力，攻击者就能发起未检测的攻击）？？细节信息？？NIDS在状态耗尽的情况下会会关闭并丢弃一些似乎没啥进展的流的状态->DoS攻击？
5. Inbound vs. outbound traffic：Bro网络入侵检测系统设计是双向流量流，信任流量的源和目的地址，并在检测流量进出是一样的。增加规范器后引起不对称性->两端都添加检测系统／把入侵检测整合到规范器？
6. Protection vs. offloading work：规范器也能替NIDS卸载工作，（丢弃错误校验和，NIDS就不用再检测校验和）

##Real world
###cold start
（跟踪每个连接从协商到开始，通过连接的建立和数据传输操作到其终止的过程）分析器在首次启动时，面对要建立连接的信息，对于已经建立连接的通讯，分析器没有建立连接时的一些信息。（TCP scubber 在建立连接时会断开之前已经建立的连接）->i. 不可避免的需要重新启动检测系统，ii. 攻击者能通过其它漏洞使机器重启。
###Attacking the Normalizer
有的规范器没有状态。（扔掉没有SYN的TCP包？）；有的又要求规范器有状态；（攻击者发送IP分段不同payload的包，规范器重新组装，那就要保存下来，攻击者一直发送很多分组的分段，而不发送完整的包，use up memory）<- 限制分片的内存，从缓存中移除最老的内容；
较困难防范的是攻击者洪范攻击下让攻击者保持状态。
1. 简单的SYN flooding攻击，SYNs发送给相同主机或多个主机。
2. ACK flooding，接收其没有状态的分组的规范器可以被设计为然后实例化状态（解决cold start）。
3. Initial window flooding，攻击者发送SYN，接受SYN ACK给服务器，不等服务器响应就大量洪泛数据，规范器就需要对这些数据进行保存。
应对措施：首先检查内存消耗以确定是否处于正常的工作状态，如果处于正常状态，规范器可以正常进行实例化，被攻击状态下重点旨在生存，适当降低效率。（目标不是抵挡Dos攻击，只保护自己和NIDS？）
###CPU overload attack
并不能像状态持有攻击能让歧义性的包通过，只会降低处理的速率。

##A system approach
为了使归一化器完全保护NIDS，原则上必须能够规范化NIDS可能与终端系统不同处理的每个可能的分组序列。由于NIDS不能在所有应用的端系统上知道所有应用状态，因此应该将工作重点放在使互联网络（IP，ICMP）和传输（TCP，UDP）层归一化的更容易处理的问题上。
解读协议头。

### The IP Identifier and Stealth Port Scans
巧妙的扫描端口而不泄露ip。
解决方案：patsies使归一化器（以加密安全但可逆的方式）干扰传入和传出分组的IP ID。 防止内部主机被用作这种扫描的patsies。 对语义的影响是任何诊断报告回送给发送方的传入数据包的IP ID的协议可能会中断。 如果规范器对它们携带的嵌入ID字段应用解扰，ICMP消息仍然可以起作用。
 对于受害机器：标准化器在每个将其转发出站点的RST分组之后发送“保持活动”确认（ACK）分组。 当ACK到达patsy时，patsy将用RST回复，就像在SYN-ACK情况下一样。这样攻击者在两种情况下都会收到同样的两次IP id增加
 
##实例
1. Reliable RSTs：  RST 很可能在到达前丢失？监视器就没法判断RST是否终止了对应的连接。如果监视器错误的进行假设，但事实上却没有断开，那么攻击者就可以在之后在连接上继续发送数据。<-解决方案：确保RST是被接受，标准器在正常转发RST包后，合成一个新的“keep-alive”，正好是B的累积确认的序列号。TCP规范要求B进行顺序进行答复， 来保持同步。如果这个连接仍然是开放的，B只能这么做，如果它关闭了，他就会发送RST来保持keep-alive。
标准化器采用规则：当从到达RST时，保持连接状态; 但随后，当从到达看到RST时，拆除状态。如果任意一方出错都可以正常，只有两方都出错会失败。
2. cold start
	规范器对在其开始执行之前已经建立的连接应该如何行为？要避免对于明显活跃的连接实例化状态，除非确认他们是连接的（否则对于各种不存在的连接的大量虚假流量将导致规范器创建大量状态，导致状态保持攻击）。
	规范器利用探针包观测receiver的保持／不保持状态来做决策。（A->B,A可信，则继续，A不可信，则剥离头部重组成“keep-alive”包，发送给B，如果B回复ACK，则正常保持连接，如果回复RES或者不回复，则断开）
	使用这样的办法，也还有一些问题没能解决，（窗口缩放选项，可以在SYN ACK建立连接时进行协商，指定TCP报头中16位窗口字段的左移值，以便使接受器窗口大于64kb，规范器一般需要判断接受器是否会接收分组，接收器会丢掉超过窗口的分组，所以规范器需要知道窗口缩放值，而cold start 不能知道窗口缩放值，因为窗口值一般在建立连接时进行协商的<-解决办法？没有很可靠的方法，规范器可以推测窗口值，一般避免这种情况，确保窗口缩放不使用，<-从TCP ACK中删除窗口缩放选项？？？<-窗口缩放功能是很重要的，所以这个操作代价是很高的）
3. Incompleteness of Normalization
	不完全清楚应用层的各种需求，归一化受限于互联网络和传输层，（就算是传输层，也不能消除所有的歧义）
	robot root->规规范器虽然可以说对于减少由模糊性提供的逃避机会非常有用，但不是一个全面的解决方案。

##implemention
norm。。。complementeness,correctness,performance.
	跟踪驱动的方法，（其中我们用正常化的输入跟踪数据包来处理，就像它已经从网络接口接收到的，并检查转换后的数据包的输出跟踪，它将转发到 另一个接口）
	at application level。
