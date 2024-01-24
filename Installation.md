### Installation

## Installation via composer 
Using Composer is the recommended way to install the Scanpak SDK for PHP. 

If Composer is installed in your project, you add the following in your composer.json file: 

1. Under require array add "scanpackde/php-sdk": "dev-master"

2. Under repositories array add array with "type" : "vcs" and "url" : "https://github.com/scanpakde/php-sdk.git"

Example: 


>
```json
"repositories":[
    {
        "type": "vcs",
        "url": "https://github.com/scanpakde/php-sdk.git"
    }
  ]
```
after that run 

>
```php
composer install
```

## Installing by Using the ZIP file
The Scanpak SDK for PHP includes a ZIP file containing all the classes and dependencies you need to run the SDK. 

Additionally, the ZIP file includes a class autoloader for the Scanpak SDK for PHP and its dependencies.

To install the SDK, download the .zip file [Scanpak Releases](https://github.com/scanpakde/php-sdk/releases), and then extract it into your project at a location you choose. 

