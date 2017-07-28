## Minimum requirements
Minimum requirements for your PHP installation are as follows:
> PHP >= 7

# Introduction #

Let's setup LAMP and laravel. 

Enable mod_rewrite for Apache 2.4 (read [How to enable mod_rewrite for Apache 2.2](http://stackoverflow.com/questions/869092/how-to-enable-mod-rewrite-for-apache-2-4), [Enabling mod_rewrite on Windows Apache for URL rewriting](https://webdevdoor.com/php/mod_rewrite-windows-apache-url-rewriting).

## Windows ##
Read [How To easy install Apache 2.4 and PHP 7 on Windows](http://www.awesomeprojects.xyz/2016/05/how-to-manually-install-apache-24-and.html).

[Installing Apache 2.4 and PHP 7 for Development on Windows](https://danielarancibia.wordpress.com/2015/09/27/installing-apache-2-4-and-php-7-for-development-on-windows/).

Apache http.conf should be:
```
DocumentRoot "E:/all/projects/git/confform"
<Directory "E:/all/projects/git/confform">
...
</Directory>

<VirtualHost *:80>
   DocumentRoot  E:/all/projects/git/confform/public
</VirtualHost>
```

Update Composer:
```
composer self-update
```


## Ubuntu ##
git clone confform project.

```
composer install
php artisan migrate REM: optional
```

## Install Laravel

See Laravel [installation](https://laravel.com/docs/5.4#installation).

Download the Laravel installer using Composer:
```
composer global require "laravel/installer"
```

### Variant 1. Confform project

```
composer install
php artisan migrate
```

### Variant 2. Create new project 

Create an empty project:
```
laravel new confform
```


## GitHub

Clone the git repository to the created 'confform-git' folder:
```
$ git clone https://github.com/componavt/confform.git confform-git
```

Copy all files from Git to the new confform folder:
```
$ cp -a confform-git/. confform/
```

Remove the folder `confform-git`:
```
rm -rf confform-git
```


## Laravel framework file permission

See [Laravel framework file permission - Security](https://laracasts.com/discuss/channels/general-discussion/laravel-framework-file-permission-security)

```
sudo chgrp -R www-data storage bootstrap/cache
sudo chmod -R ug+rwx storage bootstrap/cache
```

## Laravel keys

```
php artisan key:generate
```

# MySQL #
```
CREATE DATABASE confform;

CREATE USER 'confform'@'localhost' IDENTIFIED BY 'some password';
GRANT ALL ON confform.* TO confform@'localhost' identified by 'some password';
FLUSH PRIVILEGES;
```

## .env
Renamed the .env.example file to .env

Type passwords in the .env file: 
```
DB_DATABASE=confform
DB_USERNAME=confform
DB_PASSWORD=secret