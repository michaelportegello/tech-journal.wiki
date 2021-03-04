For docker there is another group other than sudo that is important to have set up for your users. 

The group is called docker and users in this group arere able to attempt all of the docker commands without using "sudo".

Adding user to docker group:
1. sudo usermod -aG docker [user]

Verify addition to group:

2. su - [user]

3. id - nG