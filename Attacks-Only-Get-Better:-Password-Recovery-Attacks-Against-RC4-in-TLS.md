虽然RC 4 在近年来被发现存在较多的漏洞，但是在TLS的加密使用中仍然具有30%左右。作者提出 BasicAuth，来恢复受TLS 保护的密码。利用贝叶斯分析方法，通过先验明文分布和密钥流分布统计产生后验明文的概率。


--For both applications, we have significant success rates with only S = 2 26 ciphertexts, in contrast to the roughly 2 34 ciphertexts required in [2]. This is because we are able to force the target passwords into the first 256 bytes of plaintext, where the large single-byte biases in RC4 keystreams come into play.


We have presented plaintext recovery attacks that derive from a formal Bayesian analysis of the problem of estimating plaintext likelihoods given an a priori plaintext distribution, suitable keystream distribution information, and a large number of encryptions of a fixed plaintext under independent keys.