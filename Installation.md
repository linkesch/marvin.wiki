## Requirements

- PHP 5.3.3 and later
- SQLite3 (or any other database supported by [Doctrine DBAL](http://docs.doctrine-project.org/projects/doctrine-dbal/en/latest/reference/configuration.html) - MySQL, PostgreSQL, Microsoft SQL Server, Oracle and more...)

## Via Composer

The **recommended** way to start with Marvin is via Composer:

1. Install [Composer](https://getcomposer.org)
2. Create in your project folder file **composer.json** with this content:
```
{
  "require": {
    "marvin/marvin": "~0.1"
  },
  "scripts": {
    "post-package-install": "Marvin\\Marvin\\Install::postPackageInstall"
  }
}
```
3. Run ```composer install``` command. This will install Marvin core files and necessary [Pages](https://github.com/orthes/marvin-pages) and [Users](https://github.com/orthes/marvin-users) plugins.
4. Go to folder web/ which was automatically created (```cd web```)
5. Run ```npm install``` command
6. Run ```grunt install``` command

That's it. Now you can visit your new website powered by Marvin in a browser. You will see, that it will
automatically run final installation steps and you are ready to go.

## Via an Archive

The best way to download and install Marvin is via Composer (see above), but if you're not comfortable with it,
you can start by downloading an archive with everything included: [Download Marvin 0.1.2 as **ZIP**](https://github.com/orthes/marvin/releases/download/0.1.2/marvin.zip).

## Configuring a Web Server

Configure virtual host in Apache:

```
<VirtualHost *:80>
    ServerName domain.tld
    ServerAlias www.domain.tld

    DocumentRoot /var/www/project/web
    <Directory /var/www/project/web>
        AllowOverride All
        Order Allow,Deny
        Allow from All
    </Directory>
</VirtualHost>
```

If you use Nginx, or want to see more options also for Apache, go to [Symfony docs - Configuring a Web Server](http://symfony.com/doc/current/cookbook/configuration/web_server_configuration.html#web-server-nginx).

--
[« Home](https://github.com/orthes/marvin/wiki) | [Folder Structure »](https://github.com/orthes/marvin/wiki/Folder-Structure)