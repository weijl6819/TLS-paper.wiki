

弱hash的不安全性，MD5 和SHA-1 存在严重的不安全性，Despite some disagreement on the long-term impact of collisions, they concluded that most uses of hash functions in these protocols were not affected by collisions（尽管一些组织认为在协议中使用这些hash不会受到碰撞的影响，他们认为协议的安全性是依赖于second preimage resistance，所以一直允许MD5和sha-1在TLS中使用。）


2012年，Stevens利用MD5碰撞构造伪造的CA证书，近一步影响到很多依赖于依赖于证书安全的协议。作者后续利用对MD5碰撞进行攻击的思想，又对SHA-1进行了研究，对SHA-1的碰撞使得利用SHA-1构造的证书也具有严重的不安全性。

