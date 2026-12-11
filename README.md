# Laravel Swagger

Add an interactive Swagger UI documentation page to your Laravel API with one Artisan command. The package publishes the docs view and a starter `swagger.yaml` you extend with your own endpoints.

[![Latest Stable Version](https://poser.pugx.org/ladumor/laravel-swagger/v)](https://packagist.org/packages/ladumor/laravel-swagger)
[![Total Downloads](https://poser.pugx.org/ladumor/laravel-swagger/downloads)](https://packagist.org/packages/ladumor/laravel-swagger)
[![License](https://poser.pugx.org/ladumor/laravel-swagger/license)](LICENSE.md)

<a href="https://www.buymeacoffee.com/ladumor" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-red.png" alt="Buy Me A Coffee" style="height: 60px !important;width: 217px !important;" ></a>

## Documentation

**Full documentation: [ladumortech.com/open-source/laravel-swagger](https://ladumortech.com/open-source/laravel-swagger)**

Writing your API description, bearer token auth, file uploads, keeping the docs private, customising the page and troubleshooting are all there.

## Quick start

Requires PHP 5.6+ and Laravel 5.4+.

```bash
composer require ladumor/laravel-swagger --dev
php artisan laravel-swagger:generate
```

Add a route in `routes/web.php`:

```php
Route::view('/swagger-docs', 'swagger.index');
```

Then open `/swagger-docs` and edit `public/swagger/swagger.yaml` to describe your API.

> Run the generate command only once: it overwrites both published files every time it runs.

## Other packages

* [Laravel One Signal](https://ladumortech.com/open-source/one-signal): push, email and SMS notifications
* [Laravel PWA](https://ladumortech.com/open-source/laravel-pwa): turn a Laravel site into an installable app

## Video tutorials

Learn Laravel packages on the [YouTube channel](https://www.youtube.com/c/LaravelPackageTutorial).

[<img src="https://img.youtube.com/vi/yMtsgBsqDQs/0.jpg" width="580">](https://www.youtube.com/c/LaravelPackageTutorial)

## License

The MIT License (MIT). See [LICENSE.md](LICENSE.md).
