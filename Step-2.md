# Migrate all the WordPress data @ cloud server to your local docker environment

## Preparation
- You need locally deployed WordPress projects beforehands. I highly recommend to use my [docker version](https://github.com/Shinya-GitHub-Center/wordpress-local-docker) to install into your local machine. (If you prefer to test multiple WordPress environment at the same time, [this](https://github.com/Shinya-GitHub-Center/wordpress-simulocal-docker) gonna fit you!)
- You need a proprietary CLI tool provided from each clould vendors. Please use [awscli](https://github.com/Shinya-GitHub-Center/awscli-docker) for AWS server, and [azucli](https://github.com/Shinya-GitHub-Center/azucli-docker) for Azure server.
- You need mysql-client installed into your local machine (not in the docker container, but in the host computer)
- I recommend to match the php version (8.1 is advisable as of Nov 2023) between cloud and local wordpress environment.

## Procedure

1. Export dump file on the cloud server, copying the dump file into your local machine (`workdir` folder@awscli or azucli container)

* @awscli or azucli container (database username is the one you created upon WordPress installation at cloud server)
```
ssh db 'mysqldump -u <db_user_name> -p<password> --single-transaction --no-tablespaces <database_name>' > cloud_db_dump.sql
```

2. Copy the cloud server's wordpress `html` directory to your local machine

* @awscli or azucli container
```
ssh web 'tar zcf - -C /var/www/ html' | tar zxf - -C ~/workdir/
```

3. Delete the current database in the local docker (make sure your local database container is being up prior to doing this procedure)
* @your local machine (make sure mysql-client is already installed to your local machine to execute the mysql command)
```
docker exec -i <db_container_name> mysql -u local -plocal0000 -e "DROP DATABASE wp_local_docker;"
```

4. Create a new database prior to import the dump file 

* @your local machine
```
docker exec -i <local_db_container_name> mysql -u local -plocal0000 -e "CREATE DATABASE wp_local_docker DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;"
```
5. Execute the following command to import dumpfile into your local database  
(if you got a syntax error upon importing the file, modify the sql file to get rid of the first line "warning message")

* @your local machine
```
docker exec -i <db_container_name> mysql -u local -plocal0000 wp_local_docker < /path/to/cloud_db_dump.sql
```
6. Copy the docker project's `wp-config.php` file and `wp-config-docker.php` file to somewhere, then delete its wordpress `html` folder and replace with the `html` folder which was copied from the cloud server
7. Copy the `wp-config-docker.php` file into the `html` folder, then replace the `wp-config.php` file with the one copied at the #6 procedure
8. Open `wp-config.php` file and add the following definitions **right after**  `/* Add any custom values between this line and the "stop editing" line. */` line or **right before** `/* That's all, stop editing! Happy publishing. */` line of the `wp-config.php` file
```
/** The address where WordPress core files reside */
define( 'WP_HOME', getenv_docker('WORDPRESS_WP_HOME', 'http://localhost') );

/** The address for people to type in to reach WordPress */
define( 'WP_SITEURL', getenv_docker('WORDPRESS_WP_SITEURL', 'http://localhost') );
```
9. Re-generate auth keys and paste them into `wp-config.php` file
10. Add the following keys and values to the `.env` file (If you are using my [wordpress-simulocal-docker](https://github.com/Shinya-GitHub-Center/wordpress-simulocal-docker), please replace the localhost name with your unique loopback IP address)
```
WORDPRESS_WP_HOME="http://localhost"
WORDPRESS_WP_SITEURL="http://localhost"
```
11. Change the `.env` file's "table_prefix" value to the one used at the cloud database's table prefix name, if necessary
12. Re-create your docker containers and re-connect to the localhost server

* @your local machine (where wordpress's docker-compose.yml exists)
```
docker compose down
docker compose up -d
```
* @your browser (If you are using my [wordpress-simulocal-docker](https://github.com/Shinya-GitHub-Center/wordpress-simulocal-docker), please replace the localhost name with your unique loopback IP address)
```
http://localhost/wp-admin
```
13. (in place of the procedure #8) : If you want to change the wordpress URL permanently, please add the following update commands **after** `require_once ABSPATH . 'wp-settings.php';` line of the `wp-config.php` file (You need to remove the update commands from the `wp-config.php` file after you successfully logged in to admin dashboard)
```
update_option( 'home', getenv_docker('WORDPRESS_WP_HOME', 'http://localhost') );
update_option( 'siteurl', getenv_docker('WORDPRESS_WP_SITEURL', 'http://localhost') );
```

## Other Information
After finished migration, the following values now have been changed to the new one (the ones inherited from cloud server's WordPress)
- Table Prefix of the database
- Site title of the WordPress
- User Name of the WordPress (not the database's username)
- Password of the WordPress (not the database's password)
- Email Address
