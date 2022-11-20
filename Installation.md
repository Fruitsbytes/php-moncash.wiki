# [Installation](#installation)

The preferred way to install this extension with all it's dependencies, is
through [composer](http://getcomposer.org/download/).

### Shell

You can run the installation composer command from the root of your project:

```shell
composer require fruitsbytes/php-moncash
```

alternatively :

```shell
php composer.phar require --prefer-dist fruitsbytes/php-moncash "*"
```


### Config file

or update your `composer.json` and add the package in the `require` section:

```json
{
  "require": {
    "fruitsbytes/php-moncash": "*"
  }
}

```

Run the installation command

```shell
composer install
```

