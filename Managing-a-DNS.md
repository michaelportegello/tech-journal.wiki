# Reverse Lookup Zone

1. Navigate to "Reverse Lookup Zones" and create a new zone within your DNS manager.
2. Enter your network ID - the first three octets into the wizard shown below

![image](https://user-images.githubusercontent.com/70924561/93154781-7ed9f600-f6d2-11ea-8966-975b6f75baf6.png)

# Forward Lookup Zone
![image](https://user-images.githubusercontent.com/70924561/93154582-f8bdaf80-f6d1-11ea-9fef-da51db3ac440.png)

[For more information on Forward Lookup Zones](https://www.mustbegeek.com/understanding-forward-and-reverse-lookup-zones-in-dns/)

To create this forward lookup zone for the new domain we will need to create a PTR record and set up a reverse lookup zone.

After setting up the reverse look up zone go back to your forward lookup zone and create a new host.

![image](https://user-images.githubusercontent.com/70924561/93155094-47b81480-f6d3-11ea-883b-ccb5a4f11476.png)

As seen in this image you will need to uncheck, apply, recheck, and apply.
# Creating Users

We will be creating two user accounts, an administrator with elevated privileges and a user.

