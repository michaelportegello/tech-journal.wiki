## Creating the RSA Keypair

* ssh-keygen -t rsa -C "name"

Now copy your key over to the repo

* cp ~/.ssh/key.key

Now create a script similar to the following:

![image](https://user-images.githubusercontent.com/70924561/110715335-082a3b00-81d3-11eb-8e69-dc7cc0738e13.png)

If you're on an operating system other than ubuntu you will have to RemitRootLogin through the SSHD_conf.