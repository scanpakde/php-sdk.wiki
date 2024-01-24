```php
use Scanpack\Scanpack;
use Scanpack\Shipping\ShippingMethods;

    $token = 'YOUR APP TOKEN';
    $testMode = true;

    $scanpack = new Scanpack($token, $testMode);

    $shippingMethod = new ShippingMethod($scanpack);

    try {
        $response = $shippingMethods->getShippingMethods();

        // Example Response
        /* array:6 [▼
             "headers" => array:8 [▶]
             "request" => null
             "success" => true
             "http_code" => 200
             "message" => null
             "data" => array:4 [▼
               0 => array:10 [▼
                 "id" => "96vyGZ"
                 "name" => "Flat"
                 "description" => "Testing"
                 "for_return" => false
                 "max_weight" => "200.000"
                 "max_width" => "9999.000"
                 "max_height" => "9999.000"
                 "max_length" => "9999.000"
                 "on_pallet" => false
                 "rates" => array:2 [▼
                   0 => array:5 [▼
                     "id" => "96vyGZ"
                     "name" => "Asendia 0-30 KG"
                     "for_return" => false
                     "on_pallet" => false
                     "shipping_fee" => "100.000"
                   ]
                   1 => array:5 [▶]
                 ]
               ]
               1 => array:10 [▼
                 "id" => "PGgP6q"
                 "name" => "Flat With Service Point Bring"
                 "description" => "Flat By Bring"
                 "for_return" => false
                 "max_weight" => "500.000"
                 "max_width" => "500.000"
                 "max_height" => "500.000"
                 "max_length" => "500.000"
                 "on_pallet" => false
                 "rates" => array:1 [▼
                   0 => array:5 [▼
                     "id" => "PGrjGL"
                     "name" => "Another Cheap Rate No Service Point"
                     "for_return" => false
                     "on_pallet" => false
                     "shipping_fee" => "8.500"
                   ]
                 ]
               ]
               2 => array:10 [▶]
               3 => array:10 [▶]
             ]
           ] */
        } catch (ScanpackValidationException $validationException) {
            print_r($validationException->getValidationErrors());
        } catch (ScanpackServerErrorException $serverErrorException) {
            print_r([
                'message' => $serverErrorException->getMessage(),
                'Scanpack_event_id' => $serverErrorException->getEventId()
            ]);
        } catch (ScanpackAuthorizationException $authorizationException) {
            print 'Your app does not have the needed token scope';
        } catch (ScanpackAuthenticationException $authenticationException) {
            print "You are not authenticated. Please check your token.";
        }
    }
```