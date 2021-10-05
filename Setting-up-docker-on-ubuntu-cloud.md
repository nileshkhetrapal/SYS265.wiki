1. First step is to either generate or locate the netplan files.
Netplan is a utility that is annoying but gets the job done fairly fast.
2. ![image](https://user-images.githubusercontent.com/71113185/135931109-d0aeef23-63e2-47de-9ef8-450cac34c386.png)
3.![image](https://user-images.githubusercontent.com/71113185/135931745-7c4e5a60-0df1-47ea-b422-3cef0bafcf93.png)
![image](https://user-images.githubusercontent.com/71113185/135932203-6797142c-3539-4818-b93a-0ac1cdddaeee.png)
4.
![image](https://user-images.githubusercontent.com/71113185/135932361-ac99b5e1-1949-418b-8bfd-ae1f0893f1e4.png)
5. To add another named sudo user
![image](https://user-images.githubusercontent.com/71113185/135933481-653a9eaa-f24b-4a12-83b7-1fa240128c89.png)


6. Add docker compose to mess
![image](https://user-images.githubusercontent.com/71113185/135936095-753d29e3-5cd5-4a26-9657-a12ec4c4de82.png)

7. Testing
![image](https://user-images.githubusercontent.com/71113185/135936628-400f11af-adcb-4136-af29-3ec8fe2de8ea.png)

8.
![image](https://user-images.githubusercontent.com/71113185/135936894-f55bc162-12ee-410a-b484-2fb59b223a08.png)

9.
Allow the weird port
![image](https://user-images.githubusercontent.com/71113185/135937571-36fd56dd-1161-46f5-ba2a-e349fe58ecf9.png)

10.![image](https://user-images.githubusercontent.com/71113185/135937571-36fd56dd-1161-46f5-ba2a-e349fe58ecf9.png)
11.
Create an empty project directory.

You can name the directory something easy for you to remember. This directory is the context for your application image. The directory should only contain resources to build that image.

This project directory contains a docker-compose.yml file which is complete in itself for a good starter wordpress project.

Tip: You can use either a .yml or .yaml extension for this file. They both work.

Change into your project directory.

For example, if you named your directory my_wordpress:

 cd my_wordpress/
Create a docker-compose.yml file that starts your WordPress blog and a separate MySQL instance with volume mounts for data persistence:

version: "3.9"
    
services:
  db:
    image: mysql:5.7
    volumes:
      - db_data:/var/lib/mysql
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: somewordpress
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: wordpress
    
  wordpress:
    depends_on:
      - db
    image: wordpress:latest
    volumes:
      - wordpress_data:/var/www/html
    ports:
      - "8000:80"
    restart: always
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: wordpress
      WORDPRESS_DB_NAME: wordpress
volumes:
  db_data: {}
  wordpress_data: {}
12. https://docs.docker.com/samples/wordpress/