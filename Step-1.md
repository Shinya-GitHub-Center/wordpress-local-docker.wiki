# Migrate all your local docker WordPress data to WordPress @ cloud server

## Preparation
- You need locally deployed WordPress projects beforehands. I highly recommend to use my [docker version](https://github.com/Shinya-GitHub-Center/wordpress-local-docker) to install into your local machine. (If you prefer to test multiple WordPress environment at the same time, [this](https://github.com/Shinya-GitHub-Center/wordpress-simulocal-docker) gonna fit you!)
- You need a proprietary CLI tool provided from each clould vendors. Please use [awscli](https://github.com/Shinya-GitHub-Center/awscli-docker) for AWS server, and [azucli](https://github.com/Shinya-GitHub-Center/azucli-docker) for Azure server.
- You need mysql-client installed into your local machine (not in the docker container, but in the host computer)
- I recommend to match the php version (8.1 is advisable as of Nov 2023) between cloud and local wordpress environment.

## Procedure

1. Make sure your local database container is being up, then run the following command to export dump file of the local db container
- @your local machine
```
docker exec -it <local_db_container_name> mysqldump -u local -plocal0000 --single-transaction --no-tablespaces wp_local_docker > local_db_dump.sql
```
2. Copy the 'dumped file' and local wordpress 'html folder' into the workdir directory of awscli / azucli folder
3. Enter (attach to) awscli / azucli container
4. Make sure you are now in the workdir directory in the container and run the following command to copy the server's `wp-config.php` to local
```
scp web:/var/www/html/wp-config.php ./
```
5. Drop (delete) the database at cloud server
```
ssh db 'mysql -u <db_username_at_cloudserver> -p<db_password_at_cloudserver> -e "DROP DATABASE <db_name_at_cloudserver>;"'
```
6. Create a new database prior to import the dump file
- **The newly create database name <db_name_at_cloudserver> has to be the same as the one you dropped at #5**
```
ssh db 'mysql -u <db_username_at_cloudserver> -p<db_password_at_cloudserver> -e "CREATE DATABASE <db_name_at_cloudserver> DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;"'
```
7. Run the following command to import dumpfile into the cloud server's database  
(if you got a syntax error upon importing the file, modify the sql file to get rid of the first line of warning message)
```
ssh db 'mysql -u <db_username_at_cloudserver> -p<db_password_at_cloudserver> <db_name_at_cloudserver>' < local_db_dump.sql
```
8. Replace the `workdir/html/wp-config.php` file with the `workdir/wp-config.php` file.
9. Set the table_prefix value in the `wp-config.php` to the same one as your locally stored value.
10. Re-generate auth keys and paste them into `wp-config.php` file.
11. Add the following definitions right after `/* Add any custom values between this line and the "stop editing" line. */` line of the `wp-config.php` file
```
/** The address where WordPress core files reside */
define( 'WP_HOME', 'http://<public IP address of the web server at cloud>' );

/** The address for people to type in to reach WordPress */
define( 'WP_SITEURL', 'http://<public IP address of the web server at cloud>' );
```
12. Delete the `workdir/html/wp-config-docker.php` file
13. Upload the html folder to the cloud server (please do not transfer the folder directly to the `/var/www/` directory)
```
tar zcf - html/ | ssh web 'tar zxf - -C ~/'
```
14. Log in to the web server at cloud
```
ssh web
```
15. Delete the Apache's html folder, followed by replacing the `/var/www/html/` folder with the one located at home directory, then change the owner
```
sudo rm -rf /var/www/html/
sudo mv ~/html/ /var/www/
sudo chown -R www-data:www-data /var/www/html/
```
16. Restart apache server
```
sudo systemctl restart apache2
```
17. Restart database server (exit and go back to awscli / azucli container first, then connect to db server)
```
exit
```
```
ssh db
```
```
sudo systemctl restart mysql
```
18. Go back to awscli / azucli container
```
exit
```
19. @your browser
```
http://<public IP address of the web server at cloud>/wp-admin
```
20. (in place of the procedure #11) : If you want to change the wordpress URL permanently, please add the following update commands after `require_once ABSPATH . 'wp-settings.php';` line of the wp-config.php file (You need to remove the update commands from the wp-config.php file after you successfully logged in to admin dashboard)
```
update_option( 'home', 'http://<public IP address of the web server at cloud>' );
update_option( 'siteurl', 'http://<public IP address of the web server at cloud>' );
```

## Other Information
With some old versions of wordpress docker container, sometimes `wp-config-sample.php` is missing in the 'html folder', if that case please download `wp-config-sample.php` as well at procedure #4.
