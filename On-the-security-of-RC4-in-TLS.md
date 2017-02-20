由于之前发现CBC模式的不安全性，导致大量流量转向RC4加密方式，这就需要重新考量RC4 的安全性，在近年来发现了一些相关的可以利用的漏洞，作者也发现了RC4的新问题，加以利用，能够使得RC4在加密算法中产生严重的漏洞。
作者是对RC4使用的明文恢复攻击，攻击要求一个特定的明文使用RC4多次成功传输，作者主要对密文信息进行统计分析，设计的攻击方法不是很成熟，但是能够证明RC4在TLS中的安全性偏低。分别进行了 single-byte bias attack和 double-byte bias attack， single-byte bias attack勉强能达到实际应用的要求，Finished 后的前40字节能够达到超过50% 的成功率，在2 32个会话中，前220字节 能够达到96%的正确率。相较于 single-byte bias attack，第二个攻击更为有效，With 13 · 230 encryptions of the plaintext, we achieve a success rate of 100% in recovering all 16 bytes.
作者利用了贝叶斯分析方法对两种攻击方式的结果进行了分析，解释了single-byte bias attack 攻击效率的原因，和分析multi-byte bias attack 攻击的结果。
