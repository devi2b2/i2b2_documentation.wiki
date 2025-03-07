* This section provides guidelines and procedures for upgrading your i2b2 instance to a newer version.


1. Navigate to the i2b2-docker Directory:

   `cd i2b2-docker`

2. Checkout to the new Branch:

   * Make sure you are checking out respective branch as per your installation 

   * Options – localhost, production/remote database 

      `git checkout <new_release_tag>`

      `git pull`

      `docker-compose down`

      `docker-compose pull`

      `docker-compose up -d i2b2-web`

Wait for Initialization Give the container a few moments to initialize and for WildFly to start up completely.

#link to troubleshooting guide