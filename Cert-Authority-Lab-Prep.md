## Lab Prep for configuring a certificate authority.

> To start, we need to make sure we fully understand the principles behind Certificate Authorities. 

### How CA's work with TLS 

1. CA has a Private/Public Key Pair 
2. Client has a copy of the **Public key** in a CA list 
3. Server has it's Certificate signed by **CA's private key**
4. Client knows that Server Certificate is valid by checking the signature with the **CA public key**. 
