```php
$testMode = true;
$token = "Your Token Here";

$scanpak = new Scanpak($token, $testMode);
$livePrice = new LivePrice($scanpak);

$cartItems = [
    [
        'weight' => 5.0, // WEIGHT PER SINGLE ITEM !!!
        'quantity' => 3
    ],
    [
        'weight' => 1.0,
        // WEIGHT PER SINGLE ITEM !!!
        'quantity' => 10,
        // You can set your measurement to be converted to kilograms. So if it's not kilograms put the measurement unit so you will be able to get the correct price
        'weight_measurement' => 'grams'
    ]
];
//Set the props
$livePrice->setReceiverCountryCode('NO')
    ->setReceiverZipCode('1063')
    ->setCartItemsFromArray($cartItems);

//Do the actual request
try {
    $response = $livePrice->getLivePrice();
} catch (\Scanpak\Exceptions\Auth\ScanpakAuthenticationException $e) {
    print "Could not authenticate";
} catch (\Scanpak\Exceptions\Auth\ScanpakAuthorizationException $e) {
    print "Action not allowed by Scanpak";
} catch (\Scanpak\Exceptions\Auth\ScanpakEndpointNotFoundException $e) {
    print "Endpoint not found 404 !";
} catch (\Scanpak\Exceptions\ScanpakServerErrorException $e) {
    print "Scanpak returned 500 - The problem is in their machine :)";
} catch (\Scanpak\Exceptions\ScanpakValidationException $e) {
    print "Validation Exception please fix the following errors";
    dump($e->getValidationErrors());
}


```

### Example Response
```php
{
  "success": true,
  "message": null,
  "http_code": 200,
  "data": {
    "shipping_method_name": "Flat",
    "shipping_method_id": "96vyGZ",
    "shipping_rate_name": "Asendia 0-30 KG",
    "price": "119.00"
  }
}
```