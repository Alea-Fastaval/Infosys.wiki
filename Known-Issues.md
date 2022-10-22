Error 500 trying to print participant sheet:  
This may be an issue with missing barcode generator
  * Use `sudo pear install Image_Barcode` to install barcode generator using PEAR

***
Getting an error related to `syntax error, unexpected 'new' (T_NEW)`
* /usr/share/php/Image/Barcode.php line 80 doesn't work on newer versions of PHP  
changing it from  
`@$obj =& new $classname();`  
to  
`$instance = new $classname();`  
`@$obj =& $instance;`  
seems to work