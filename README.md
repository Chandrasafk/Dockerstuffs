This is a project to host a taskmanager web application in Docker. There will be two containers in Docker Compose - taskmanager (Flask behind Gunicorn on port 8000) and nginx (reverse proxy listening on port 80) connected to your AWS RDS MySQL database.
The build context is the folder where all of these files are present.
In order to run the application, please follow the below steps -
  1. Set up an AWS RDS MySQL DB with public access as YES because this project was run in a virtual machine outside of RDS's VPC. This way connections can actually be successful.
  2. Keep the .env file(KEY=VALUE format) ready with values for DB_HOST, DB_USER and DB_PASSWORD.
  3. Please ensure MySQL is running in your system. In the case of my virtual machine, I have installed mariadb.
  4. Login to the database with your credentials and endpoint from the AWS RDS. Create a database called taskmanager and use it. Create table tasks and confirm its present before exiting. Follow the below queries for reference.
  5. Build and bring up the Docker Compose file. This will start both containers and bring up the application.
  6. If you access the application in the same machine as where the containers are up, the application is accessible directly by using localhost or the VM IP. If port forwarding is used(eg - To open application outside of VM/host machine using let's say Oracle VirtualBox), make sure to add the guest port and host port and then access localhost with that host port.

Queries -
**Login to MySQL db -**
sudo dnf install -y mariadb105
mysql --version
mysql -h <YOUR_RDS_ENDPOINT> -P 3306 -u <DB_USER> -p
CREATE DATABASE IF NOT EXISTS taskmanager;
USE taskmanager;

CREATE TABLE IF NOT EXISTS tasks (
  id INT AUTO_INCREMENT PRIMARY KEY,
  title VARCHAR(255) NOT NULL
);

SHOW TABLES;
DESCRIBE tasks;
EXIT;
