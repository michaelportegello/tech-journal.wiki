# Creating Users

We will be creating two user accounts, an administrator with elevated privileges and a user.
### Admin Account
1. Navigate to the active directory and local your local domain and find the users folder.
2. Right click --> New --> User
3. Fill in first name/last name aswell as a distinction that this will be an admin account.
   ex. user(admin), userA, user(adm) (michael.portegello-adm)
4. Now right click this new user --> Add to a group --> add to the "Domain Admins" group.

### User Account
1. Navigate to the active directory and local your local domain and find the users folder.
2. Right click --> New --> User
3. Fill in first name/last name

You should now have two users similar to the image below.

![image](https://user-images.githubusercontent.com/70924561/93155599-784c7e00-f6d4-11ea-90bc-5a3b9d8b1419.png)

# Adding a Workstation to the Domain
1. Within your workstation navigate to the system properties

![image](https://user-images.githubusercontent.com/70924561/93155784-dd07d880-f6d4-11ea-8461-6e633656b591.png)

2. Enter the domain you wish your computer to join (the root domain from earlier)

3. You will need to access the administrator account you just created and enter its credentials for permission to add this workstation to the domain.

4. Restart workstation.

![image](https://user-images.githubusercontent.com/70924561/93155989-37a13480-f6d5-11ea-8243-ce39dfa7a362.png)


Hopefully you will now be within your new domain.