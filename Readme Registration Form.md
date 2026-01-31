# Registration Form Deployment using Nginx, PHP, and MySQL  
 
## Introduction 

### This project demonstrates the deployment of a web-based registration form using Nginx, PHP, and MySQL on an AWS EC2 (Amazon Linux 2) instance.User data submitted through the form is securely stored in the MySQL database.

****
  #  Architecture Overview

![](./img/drawio.png)


# Form Fields:

* ID (auto-increment in DB)

* Name

* Email

* Website

* Comment

* Gender (Male, Female, Other)
****

# Technology Stack:

 <table>                  

 <tr>
            <td>component  </td>
            <td>Technology</td>
            <td>Purpose</td>
        </tr>


<tr>
            <td>Cloud Server  </td>
            <td>AWS EC2 (Amazon Linux 2)</td>
            <td>Host the application</td>
        </tr> 

<tr>
            <td>Web Server</td>
            <td>Nginx</td>
            <td>Serve web pages</td>
        </tr>

<tr>
            <td>Backend Language</td>
            <td>php</td>
            <td>Process form and interact with MySQL</td>
        </tr>

 <tr>
            <td>Database</td>
            <td>MySQL (MariaDB)</td>
            <td>Store registration data</td>
        </tr>

<tr>
            <td>Browser</td>
            <td>Any modern browser</td>
            <td>Access the form</td>
        </tr>
            
   # </table>
****


#  Workflow
*  User accesses the form → index.php served by Nginx

* User fills details → submits via POST

* register.php handles form → inserts data into MySQL

* User sees success/error message

* Admin/developer can verify data in MySQL

***

# Step-by-Step Implementation

## STEP 1: Launch EC2 Instance

### Theory : EC2 is a cloud-based virtual server. Amazon Linux 2 is optimized for AWS. Security Group should allow SSH (22) and HTTP (80).

## Steps:

* AWS Console → EC2 → Launch Instance

* Select Amazon Linux 2 AMI

* Instance type: t2.micro (free tier)

* Configure Security Group: SSH 22, HTTP 80

### screenshot
 
![](./img/registration.png)


## STEP 2: SSH Login

### Theory:  SSH allows secure remote access to the server.
### Command:
    ssh -i your-key.pem ec2-user@EC2_PUBLIC_IP

### screenshot

![](./img/ssh.png)

## STEP 3: Update System

### Theory: Updating packages ensures latest security patches and bug fixes are applied.

### Command:
          sudo yum update -y

## STEP 4: Install Nginx

### Theory: Nginx is a web server that serves HTML/PHP pages.

### Command:

     sudo yum install  nginx1 -y
     sudo systemctl start nginx
     sudo systemctl enable nginx

### screenshot

![](./img/install%20nginx.png)

## STEP 5: Install MySQL (MariaDB)

### Theory:MySQL is a relational database used to store registration data.

### Command:

     sudo yum install mariadb105-server -y
     sudo systemctl start mariadb
     sudo systemctl enable mariadb

### screenshot

![](./img/mariadb.png)

## STEP 6: Create password & Database 

### Theory: Set a password for MySQL user to secure access, then create a database to store structured data.

### Command:
     
    bash 

           sudo mysql

    sql  
          alter user root@localhost identified by 'root';
          CREATE DATABASE registration_db;
          EXIT;

### screenshot
![](./img/crate%20databases.png)

## STEP 7: Create Table with ID, Name, Email, Website, Comment, Gender

### Theory: Defines the table structure for storing registration data.

### Command:
    bash

         sudo mysql -u root -p

    sql
          create table student(id int auto_increment  primary key , name    varchar(15), email varchar(50), website varchar(300), comment varchar(300), gender varchar(15), unique(email));
          Exit;

### screenshot
![](./img/table.png)

### STEP 8:Install PHP and MySQL Connector

### Theory:PHP is used for server-side processing. php-mysqlnd allows PHP to connect to MySQL.

### Command:
     yum install php -y

### screenshot
![](./img/php%20install.png)

### connector
    sudo yum install php8.4-mysqlnd.x86_64 -y

### screenshot
![](./img/connector.png)

### STEP 9: Start PHP-FPM

### Theory:Nginx cannot execute PHP directly. PHP-FPM handles PHP execution.

### Command:

     sudo systemctl start php-fpm
     sudo systemctl enable php-fpm    

### STEP 10: Configure Nginx for PHP

### Theory:Connects Nginx to PHP-FPM so PHP files are executed correctly.

### Command:

      sudo nano /etc/nginx/nginx.conf

* Add in server block:

      location ~ \.php$ {
       root /usr/share/nginx/html;
       fastcgi_pass unix:/run/php-fpm/www.sock;
       fastcgi_index index.php;
       include fastcgi.conf;
        }

### screenshot
![](./img/conf.file.png)

* Restart services:

      sudo systemctl restart nginx
      sudo systemctl restart php-fpm

### STEP 11: Create Registration Form (signup.html)

### Theory: HTML form collects user input. POST method ensures data is sent securely.

### Command:

      sudo nano /usr/share/nginx/html/signup.html

### screenshot
![](./img/signup.html.png)

###  STEP 12: Create PHP Script to Save Data (submit.php)

### Theory:PHP connects to MySQL, inserts form data, and shows success/error message.

### Command:

     sudo nano /usr/share/nginx/html/submit.php

### screenshot

![](./img/submit.php.png)

### STEP 13: Test in Browser

### Theory:End-to-end test: Browser → Nginx → PHP-FPM → MySQL → PHP → Browser

    URL:

          http://EC2_PUBLIC_IP/signup.html

### screenshot
![](./img/from.png)

*    ##  Fill form → Submit → Success message

### screenshot
![](./img/fill%20from.png)

*    ## Verify data in MySQL

### screenshot

![](./img/submit%20from.png)

### STEP 14: Verify Data in MySQL

### Theory:Ensure registration data is correctly saved in database.

### Command:
    
    bash
           sudo mysql -u root -p

    sql
            USE registration_db;
            SELECT * FROM users;

### screenshot

![](./img/entri%20db.png)

# Summary   
### This project involves deploying a registration form on an AWS EC2 instance using Nginx, PHP, and MySQL. Nginx acts as the web server, PHP processes user input, and MySQL securely stores the registration data. The form collects details such as ID, Name, Email, Website, Comment, and Gender, with data sent using the POST method for security. The application is scalable and can be extended with features like login systems or admin panels.
