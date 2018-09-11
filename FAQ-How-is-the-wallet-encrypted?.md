### The wallet uses two different methods of encryption:

* Your private key and genomic files are encrypted using AES-256-CBC. The private key is decrypted only briefly, when you need execute an action in the wallet like decrypt a genomic or transfer it to a new owner; for this you need to enter your PIN code. This is done in order to minimize the amount of time during which sensitive information is unencrypted in your computer’s memory.

* We also use a RSA Asymetric encryptation to generate new keys when you generate the entropy to create those.