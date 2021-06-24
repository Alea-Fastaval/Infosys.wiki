(work in progress)

* Set up a database
* Check out infosys repository
* run ./docker/composer-installer.sh
* run ./docker/composer.phar install 
* Create config.ini file in ./include/
* Copy database from last year
* Update dates in gdsvagter and indgang - 
[useful commands for this](https://github.com/DreamSpawn/Infosys/wiki/Useful-SQL-commands)
* [Set up socket for fastcgi](https://github.com/DreamSpawn/Infosys/wiki/Setting-up-socket-for-fastcgi) to use in ngninx config
* add directory ./public/uploads
* Add site to nginx that uses the new repo
* Reset signup (check error log to see which tables need to be emptied)

Note:
* If you're moving the old infosys, make sure to get Peter to add the host to the certificate on the proxy