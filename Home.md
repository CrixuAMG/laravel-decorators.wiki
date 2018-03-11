# Welcome to the laravel-decorators wiki!
This wiki has been written to provide documentation on how to use laravel-decorators within your Laravel 5+ project.
If you've got any problems, please use this wiki, provided answers in the issues section on GitHub or create an issue yourself.

## Installation
Run the following command within your terminal application: 
```sh
composer require crixuamg/laravel-decorators
```

Then, publish the config file using
```sh
php artisan vendor:publish
```

Using Laravel < 5.5? Go to your `config/app.php` and add the service provider:

```php
CrixuAMG\Decorators\DecoratorServiceProvider::class,
```

## Usage
Run `php artisan make:provider RepositoryServiceProvider`.
Then, within the newly created provider register any set of class that you want to use the decorator pattern with.
Example:
```php
    use CrixuAMG\Decorators\Handler;

    public function register() 
    {
        /**
         * User repository
         */
        decorator()->decorate(UserContract::class, [
            UserRepository::class,
            UserCache::class,
        ]);
    }
```