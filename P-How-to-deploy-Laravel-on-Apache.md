# How to deploy a Laravel project on an Apache server
- https://laravel-news.com/subfolder-install
- https://github.com/nvbach91/4IZ278-2020-2021-LS/issues/273

In this guide, you will learn how to deploy your Laravel project on an Apache server, e.g. esotemp.vse.cz

## Step 1 - Create a Laravel project via composer on your local machine
```console
$> composer create-project laravel/laravel my-project
```
- This command will download and install a fresh copy of Laravel in a new `my-project` folder within your current directory.
- Test and develop your project locally at http://localhost:8000
```console
$> cd my-project
$> php artisan serve
```

## Step 2 - Upload the entire project to your Apache server
- upload the Laravel `my-project` folder (including the `vendor` folder) to your Apache web root folder
- add write `+w` permissions for `/my-project/storage/` and all files and folders inside it (recursively for `/my-project/storage/`)

![image](https://user-images.githubusercontent.com/20724910/220967261-098627fb-3297-47d2-9fef-d0dcfb8356ea.png)

## Step 3 - Create the public-accessible app folder with the necessary files
- create a new folder `app` - you can name this folder however you want, depending on how the URL to your application should look like
- inside this folder create the following 3 files `.htaccess`, `index.php`, and `robots.txt`
- then upload this folder to your Apache web root folder (next to the `my-project` folder)

![image](https://user-images.githubusercontent.com/20724910/220965100-64fe65d9-9b17-42d7-911c-37e3be844f6a.png)

`/app/.htaccess`
```apacheconf
Options -Indexes

RewriteEngine On

# Handle Authorization Header
RewriteCond %{HTTP:Authorization} .
RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]

# Redirect Trailing Slashes If Not A Folder...
RewriteCond %{REQUEST_FILENAME} !-d
RewriteCond %{REQUEST_URI} (.+)/$
RewriteRule ^ %1 [L,R=301]

# Send Requests To Front Controller...
RewriteCond %{REQUEST_FILENAME} !-d
RewriteCond %{REQUEST_FILENAME} !-f
RewriteRule ^ index.php [L]
```

`/app/index.php` - if your project folder has a different name, replace the file paths with the correct name of your project folder
```php
<?php
use Illuminate\Contracts\Http\Kernel;
use Illuminate\Http\Request;

define('LARAVEL_START', microtime(true));

// Check If The Application Is Under Maintenance
if (file_exists(__DIR__.'/../my-project/storage/framework/maintenance.php')) {
    require __DIR__.'/../my-project/storage/framework/maintenance.php';
}

// Register The Auto Loader
require __DIR__.'/../my-project/vendor/autoload.php';

// Run The Application
$app = require_once __DIR__.'/../my-project/bootstrap/app.php';

$kernel = $app->make(Kernel::class);

$response = tap($kernel->handle(
    $request = Request::capture()
))->send();

$kernel->terminate($request, $response);
```

`/app/robots.txt`
```
User-agent: *
Disallow:
```

## Step 4 - Test your app
- go to you app's URL, e.g. https://esotemp.vse.cz/~xname/app/

## Step 5 - Hide your project folder
- we do not want to expose the Laravel files and any sensitive information in the `.env` file
- currently, if anyone goes to `https://esotemp.vse.cz/~xname/my-project/.env` they will be able to view the content of this file, which is obviously dangerous
- to hide everything inside the `my-project` folder, create the following `.htaccess` file and upload it to that folder

`/my-project/.htaccess`
```apacheconf
RewriteEngine on
RewriteRule ^.*$ - [R=403]
```