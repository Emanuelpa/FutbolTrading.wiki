# Programming style guide

## **Laravel Pint**

**Laravel Pint** is an automatic code style fixer for Laravel projects. It is a wrapper around PHP-CS-Fixer, designed to ensure that your PHP code follows Laravel’s coding standards effortlessly.It is an opinionated PHP code style fixer for minimalists. Pint is built on top of PHP CS Fixer and makes it simple to ensure that your code style stays clean and consistent.

## Why **Laravel Pint**?
* **Zero configuration** – Works out of the box with Laravel’s default coding style.
* **Automatic formatting** – Fixes indentation, spacing, and style issues in PHP code.
* **PSR standards** – Supports PSR-12 and Laravel’s own conventions.
* **Fast and lightweight** – Optimized for speed and ease of use.

## Installing and runnig **Laravel Pint**
Pint is automatically installed with all new Laravel applications so you may start using it immediately. You do not require to do any configuration.

The Laravel Version used in this project does not need a Pint installation, because it is included in Laravel framework. If you are using older versions, you may install Laravel Pint via Composer: 
```
composer require laravel/pint --dev
```

To tun Pint, you can instruct Pint to fix code style issues by invoking the pint binary that is available in your project's vendor/bin directory: 
```
./vendor/bin/pint
```

You also can select a specific folder or file to run Pint: 
```
./vendor/bin/pint app/Models
```

```
./vendor/bin/pint app/Models/User.php
```

If you want to know more about Laravel Pint, here is the  official documentation [Laravel Pint](https://laravel.com/docs/12.x/pint#installation)