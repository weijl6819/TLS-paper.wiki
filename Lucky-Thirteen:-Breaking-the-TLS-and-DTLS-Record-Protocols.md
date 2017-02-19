##  CBC mode attack in TLS and DTLS.
Given the complexity, the basic attack would seem to present only theoretical threat. However, variants of it are much more effective.
* The distinguishing attacks against TLS are quite practical for OpenSSL, requiring just a handful of sessions in order to reliably tell apart the encryptions of chosen messages.
* Reuse the amplification techniques to boost the time signals.
* The efficient partial recovery plaintext attack on TLS or DTLS.
* The complexity of the attack can be reduced using language models and sequential statistical techniques.


## How the attack work:
* When badly formatted padding is encountered during decryption, a MAC check must still be performed on **some** data to prevent the known timing attack. 
To explain the some:> This leaves a small timing channel, since MAC performance depends to some extent on the size of the data fragment, but it is not believed to be large enough to be exploitable, due to the large block size of existing MACs and the small size of the timing signal...from RFC. The author proved that the small time differences can be exploited because of various factors such as the size of the MAC tags, the block ciphers' block size and the number of the header bytes.

## Countermeasures:
>1. Add random time delay;--it is not a good trade-off between security and performance.
>2. Use RC4;--Firstly, the use of variable length padding in CBC-mode allows for a modicum of plaintext length hiding, and this is no longer possible when using a stream cipher. Secondly, and more importantly, the first bytes of key stream output by the RC4 generator have certain small biases, and TLS does not seem to discard these before starting encryption.--RC4 is not as safe as the author said. There are many papers in 2015 to show the fallback of the RC4
>3. Use authenticated encryption. --switch from MEE-TLS-CBC to using a dedicated authenticated encryption algorithm. Authenticated encryption was only add in TLS 1.2, it is no friendly for the low versions.
>4. Careful implementation of MEE-TLS-CBC decryption.--The key requirement is to ensure uniform processing time for all MEE-TLS-CBC ciphertexts of a given size.要求处理时间主要取决于密文长度，而不是一些特定的明文。主要的时间差异来自于MAC 处理过程，应该让处理时间和表示明文长度的内容没有关系。