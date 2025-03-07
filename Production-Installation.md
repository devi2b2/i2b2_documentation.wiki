* This section provides guidance on deploying i2b2 in a production environment, assuming you are using a PostgreSQL database on a remote production server.

1. ### Setting up subnets in the cloud

--demo

2. ### Setting up PostgreSQL DB

   * Follow the below guidelines to setup PostgreSQL DB

     > https://community.i2b2.org/wiki/display/getstarted/Chapter+3.+Data+Installation 

3. ### Deploying Client Containers and Database Connectivity

   * This section provides guidance for deploying the i2b2 web client, Wildfly service using Docker and connecting them to a pre-configured production PostgreSQL database. 
   * Clone the i2b2-docker Repository (if not already cloned):

     `git clone https://github.com/i2b2/i2b2-docker.git`

   * Navigate to the i2b2-docker Directory:

     `cd i2b2-docker`

* Checkout the Branch: 
  * Checkout to the branch that contains only the web client and WildFly service. 

     `git checkout release-v1.8.1a.0001_prod_db`

* Database Configuration: 

  * Ensure that the PostgreSQL production database is already set up and running as detailed in the previous section.

  * Update the database environment variables within the .env file to match your production database settings. This includes database host, port, username, password, and database name.

* Start the Web and WildFly Containers:

   `docker-compose up -d i2b2-web`

* Verification: 

  * Verify that the Wildfly container has started successfully using docker-compose logs Wildfly. 

  * Access the i2b2 web client in your browser using the appropriate URL and port.

