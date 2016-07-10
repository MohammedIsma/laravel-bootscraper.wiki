#Installation

1. Require the package in your project's `composer.json` in one of the following ways
   - Command line: Run `composer require "misma/laravel-bootscraper:dev-master"` 
   OR-
   - Composer.json: Add 'misma/laravel-bootscraper": "dev-master",'

2. Update your project dependencies with `composer update`:


3. Add the package to the service providers array in `config/app.php`
   > `Misma\Bootscraper\BootscrapeServiceProvider::class`


4. Publish the package configuration and related files
   `php artisan vendor:publish`


5. Modify `config/bootscraper.php` to fit project requirements