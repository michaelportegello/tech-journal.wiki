**What is Drupal?**

Drupal is a very useful web content manager that is similar to word press is design but different in execution. 

Drupal is very useful for creating a website with different types of content.

**How is it being hosted?**

The database that the Drupal service is hosted on is called PostgreSQL. 

I chose to use this as opposed to MySQL because this was not something I had used before but looked like an interesting alternative.

**How to install Drupal**

1. mkdir ~/Drupal/
2. cd ~/Drupal/
3. vi docker-compose.yml

![image](https://user-images.githubusercontent.com/70924561/109903788-47eca200-7c6a-11eb-8f60-568315f6c3f5.png)

4. docker-compose up -d

5. Navigate to address and setup database

**Notes for install**

1. Don't forget to add the port to firewall
2. Change your password in the .yml file for the database
3. To update Drupal

   docker-compose down

   docker-compose pull && docker-compose up -d
