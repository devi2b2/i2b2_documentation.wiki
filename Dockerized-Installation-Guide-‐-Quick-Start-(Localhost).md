* This guide provides the procedure for a fresh installation of i2b2 using Docker. 
* It is designed for users who are setting up a new i2b2 instance. 

### Prerequisites:

Operating System: Ubuntu 

 Software Requirements: 
 * Git 
 * Docker 
 * Docker-compose


### Setup Instructions:

1. Clone the Repository Open your terminal and execute: 

   `git clone https://github.com/i2b2/i2b2-docker.git`

2. Navigate to the Repository Directory 

   `cd i2b2-docker/` 

3. Start the i2b2 Containers 
   * Change directory to the pg folder and start the containers using Docker Compose: 

     `cd pg `

     `docker-compose up -d i2b2-web` 

   * This command will start the i2b2 Postgres, Web & Wildfly container in detached mode. 

4. Wait for Initialization Give the container a few moments to initialize and for WildFly to start up completely. 

5. Access the i2b2 Web Application 
Open your preferred web browser and navigate to: 
> http://localhost/webclient

6. Log In to the Application (make sure port 80 is forwarded) 

Use the following default credentials to log in: 

> Username: demo 

> Password: demouser