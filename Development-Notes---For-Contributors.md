If experiencing SSL issues:

run this from the project directory.
**"git config http.sslVerify false"   add --global for all projects**

If you run into this while pushing changes:
 
> error: RPC failed; result=55, HTTP code = 200
> fatal: The remote end hung up unexpectedly
> fatal: The remote end hung up unexpectedly

Then run this: 
**git config http.postBuffer 524288000 or git config --global http.postBuffer 524288000**


Node:

SSL issues:  (For people with proxy who inject new certs into their chain)

npm config set strict-ssl false