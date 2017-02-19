##  CBC mode attack in TLS and DTLS.
Given the complexity, the basic attack would seem to present only theoretical threat. However, variants of it are much more effective.
* The distinguishing attacks against TLS are quite practical for OpenSSL, requiring just a handful of sessions in order to reliably tell apart the encryptions of chosen messages.
* Reuse the amplification techniques to boost the time signals.
* The efficient partial recovery plaintext attack on TLS or DTLS.
* The complexity of the attack can be reduced using language models and sequential statistical techniques.


## How the attack work:
*When badly formatted padding is encountered during decryption, a MAC check must still be performed on **some** data to prevent the known timing attack. To explain the some:> This leaves a small timing channel, since MAC performance depends to some extent on the size of the data fragment, but it is not believed to be large enough to be exploitable, due to the large block size of existing MACs and the small size of the timing signal...from RFC. The author proved that the small time differences can be exploited because of various factors such as the size of the MAC tags, the block ciphers' block size and the number of the header bytes.


