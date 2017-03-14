背景：由于name collision导致Web Proxy Auto-Discovery(WPAD) 查询泄漏，攻击者只用注册一些特定的域名，就能够把世界各地的网络流量都重定向到攻击者的代理上面。


模型：WPAD协议是为终端系统认证代理设计的，但是它的查询很容易受到DNS spoofing attacks。内部查询泄漏到DNS根服务器，而内部命名空间现在与新gTLD域冲突。

WPAD名称冲突攻击，其中恶意域注册者可以利用泄漏的WPAD查询的名称冲突，并且从因特网上的任何地方发起MitM攻击。在此攻击中，假设受害者设备配置为使用DNS WPAD通过在内部DNS命名空间中发出WPAD查询来进行自动代理发现。这里，假设.ntld被用作iTLD，但也被委托在公共DNS命名空间。在一些常见的设置，这些查询被错误地泄漏出去。**这允许攻击者通过在新gTLD .ntld中注册域名company.ntld来为这些查询创建名称冲突**。因此，来自受影响系统的泄漏的WPAD查询（可能在因特网上的任何地方）被发送到攻击者的授权名称服务器并且被解析以获取攻击者的代理配置文件。这会导致浏览器中的所有后续Web流量或整个操作系统的流量被重定向到攻击者控制的代理。受害用户甚至可能不会识别攻击，因为WPAD代理发现在浏览器启动时完全自动化，并且一些操作系统和浏览器默认启用它，而没有用户的明确同意.

Attack surface: highly-vulnerable domains (HVDs)----(1) high persistence，被利用很久 (2) high query volume，可以被持续应用。

WPAD 查询泄漏的特征：1，定量分析：查询泄漏量很大，数量随着更多新gTLD字符串的继续授权而增加；2，来源分析：主要泄漏源于美国，泄漏源中，主要是公司内部网络；3，设备分析：公司外部使用时，很可能发生WPAD的错误查询，
从特性结果得出结论，每天有数百万个易受攻击的查询从内部网络泄漏，大多数泄漏的原因是在设备端。在常见的操作系统配置下，具有流行操作系统的设备错误地将内部域保留在内部网络之外，因此发出内部名称WPAD查询。一旦在内部网络外发布这些查询，DNS解析器就不知道本地名称服务器对于这些内部域的位置。因此，他们最终查询公共名称空间中的DNS服务器。

Attack surface quantification：利用高持久性，和高查询量设计算法进行检测，并应用于10个高度脆弱的 ASes ，使用根NXD WPAD数据集。

攻击表面和使用状态特征：1：Among the 10 top vulnerable victim ASes, ASes operating open resolvers expose the largest attack surfaces；比单个家庭接入AS 具有更多的后缀，可用于部署AS防御；2. In victim ASes, large fractions of leaked WPAD queries are for new gTLD domains defined to have high vulnerability (using our attack surface definition).所有这些AS，平均96.7％的泄漏查询在HVD中，如果这些域被注册，可利用性比率较高。3. For most of the new gTLDs, only very few SLDs are highly vulnerable。对于大多数的gTLD strings ，攻击面实际上很小。4. Most SLD strings only appear in one new gTLD’s attack surface.如果将SLD预留应用为防御策略，每个新gTLD注册中心都需要根据其WPAD查询流量模式来识别自己的SLD预留列表。5. A large portion of the attack surface domains are victim AS unique；6. While for some new gTLDs their highly- vulnerable domains have already been fully registered, the overall registration status is still in the early stage. 7. For majority of the new gTLDs that have not been fully registered yet, the attack window is opening quickly； 8. They did not find strong evidence of adversaries actively registering attack surface domains, but do observe potential blind attack registrations.

防御：
为了减少攻击的机会，新的gTLD注册管理机构，特别是那些具有大型攻击面的注册管理机构，需要确保这些高级别远程注册不是注册的，或者更仔细地处理，并提出政策来审查他们的注册。 其中一种简单的方法是保留在NXD流量中看到的所有域的注册。另一个方向是防止其在受害者AS级别泄漏，用受害者AS的攻击表面域的交集来找到常见的脆弱域。从终端用户的角度，如果WPAD代理发现服务实际上未在内部网络中使用，我们建议本地网络管理员在公司设备设置过程中在受支持的浏览器和操作系统中禁用此功能。