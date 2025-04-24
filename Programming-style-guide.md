# Programming style guide

## **Laravel Pint**

**Laravel Pint** is an automatic code style fixer for Laravel projects. It is a wrapper around PHP-CS-Fixer, designed to ensure that your PHP code follows Laravel’s coding standards effortlessly.It is an opinionated PHP code style fixer for minimalists. Pint is built on top of PHP CS Fixer and makes it simple to ensure that your code style stays clean and consistent.

## Why **Laravel Pint**?
* **Zero configuration** – Works out of the box with Laravel’s default coding style.
* **Automatic formatting** – Fixes indentation, spacing, and style issues in PHP code.
* **PSR standards** – Supports PSR-12 and Laravel’s own conventions.
* **Fast and lightweight** – Optimized for speed and ease of use.

## Runnig **Laravel Pint**
Pint is automatically installed with all new Laravel applications so you may start using it immediately. You do not require to do any configuration.

To use Pint, run this command in the console at your project root:
```
./vendor/bin/pint
```

You also can select a specific folder or file to run Pint:
In console run: 
```
./vendor/bin/pint app/Models
```

```
./vendor/bin/pint app/Models/User.php
```

## When should you use**Laravel Pint**?
Run the Pint command everytime before commiting to GitHub.

## More info
If you want to know more about Laravel Pint, here is the  official documentation [Laravel Pint](https://laravel.com/docs/12.x/pint#installation)