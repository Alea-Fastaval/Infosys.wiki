(work in progress)

* Set up a database
* Check out infosys repository
* run \<site root\>/docker/composer-installer.sh
* run \<site root\>/docker/composer.phar install 
* Create config.ini file in ./include/
* Copy database from last year
* Reset signup (check error log to see which tables need to be emptied)
* Update dates in gdsvagter, indgang and madtider - 
[useful commands for this](https://github.com/DreamSpawn/Infosys/wiki/Useful-SQL-commands)
* [Set up socket for fastcgi](https://github.com/DreamSpawn/Infosys/wiki/Setting-up-socket-for-fastcgi) to use in ngninx config
* add directory ./public/uploads
* Add site to nginx that uses the new repo
* Set up crontab for email reminders

For moving the old instance:
* Change the nginx configuration to the new host (infosysXXXX.fastaval.dk)
* Change the \<site root\>/include/config.ini so app.public_uri points to the new host
* Get Peter to add the host to the certificate on the proxy