```php
use Scanpack\Scanpack;
use Scanpack\Shipping\ShippingRate;

    $token = 'YOUR APP TOKEN';
    $testMode = true;

    $scanpack = new Scanpack($token, $testMode);

    $shippingRate = new ShippingRate($scanpack);

    try {
        $response = $shippingRate->getShippingRates();

        // Example Response
        /* array:6 [▼
            "headers" => array:6 [▶]
            "request" => null
            "success" => true
            "http_code" => 200
            "message" => null
            "data" => array:2 [▼
                0 => array:22 [▼
                "id" => "vq5jon"
                "name" => "Shipping rate demo"
                "shipping_fee" => null
                "shipping_fuel_surcharge" => null
                "from_postcode" => null
                "to_postcode" => null
                "for_return" => false
                "on_pallet" => false
                "max_weight" => null
                "min_weight" => null
                "max_height" => null
                "min_height" => null
                "max_length" => null
                "min_length" => null
                "max_width" => null
                "min_width" => null
                "is_active" => true
                "shipping_method" => array:16 [▶]
                "receiver_countries" => array:1 [▶]
                "sender_countries" => array:1 [▶]
                "created_at" => "2019-09-05T11:01:06.000000Z"
                "updated_at" => "2019-09-05T11:01:06.000000Z"
                ]
                1 => array:22 [▶]
            ]
        ] */
    }
    } catch (ScanpackValidationException $validationException) {
        print_r($validationException->getValidationErrors());
    } catch (ScanpackServerErrorException $serverErrorException) {
        print_r([
            'message' => $serverErrorException->getMessage(),
            'scanpack_event_id' => $serverErrorException->getEventId()
        ]);
    } catch (ScanpackAuthorizationException $authorizationException) {
        print 'Your app does not have the needed token scope';
    } catch (ScanpackAuthenticationException $authenticationException) {
        print "You are not authenticated. Please check your token.";
    }
```