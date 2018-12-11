# PHASE I
* HTTP server running on Node/Nginx, hosted on Ubuntu AWS (18.04.1)
* Domain (moogleteam.me) registered using namecheap
* Key pair generated to allow us to SSH into server and edit files

***

# PHASE II
* Used LetsEncrypt to get browser certificate and upgrade from HTTP to HTTPS
* A+ on SSL Labs
* Headers edited in config when Node server connected

***

# PHASE III
* Encapsulation module for encrypting RSA ciphertext, AES ciphertext, and HMAC tag into JSON object 
* Decapsulation module for decrypting JSON object into RSA ciphertext, AES ciphertext, and HMAC tag to retrieve message using private key

***

# PHASE IV
* Creating API gateways for POST and GET requests
* Testing with Postman
* Implement JWT token for login

***

# PHASE V
* Connecting front-end and back-end
* Let the client-side make API calls to server-side to post and retrieve messages