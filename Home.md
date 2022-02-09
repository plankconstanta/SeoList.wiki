# COMPOSER
init from repo:  composer install<br/>
rebuild class: composer dump-autoload<br/><br/><br/>

## PSR-0 vs PSR-4
With PSR-0, we needed to map our namespaces exactly to our directory structure. This turns out to create a lot of empty folders in the file system, which might not be the best way to do things. In some respects, I think it actually helps to keep the consistency. On the other hand, why create such a verbose directory structure if you don’t have to? Well, in PSR-0, you have to. In PSR-4 however, you can shorten your directory structure while still using the same lengthy namespacing.


## LINKS
[composer autoload](https://klisl.com/composer_autoload.html)<br/>
[composer PSR0 & PSR4](https://www.phptutorial.net/php-oop/php-composer-autoload/)<br/>
[composer autoload: classmap vs psr-0 vs psr-4](https://medium.com/tech-tajawal/php-composer-the-autoloader-d676a2f103aa)<br/>
[composer autoload: classmap vs psr-0 vs psr-4](https://vegibit.com/composer-autoloading-tutorial/)