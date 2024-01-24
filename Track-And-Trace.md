```php
use Scanpak\Scanpak;
use Scanpak\Shipping\ShippingMethods;
use Scanpak\Shipping\TrackAndTrace;
    $token = 'YOUR APP TOKEN';
    $testMode = true;
    $urls = Scanpak::APP_URLS;
    $url = $urls['dev_env'];
    $scanpak = new Scanpak($token, $testMode, $url);
    $trackAndTrace = new TrackAndTrace($scanpak);
    try {
        $result = $trackAndTrace->trackAndTrace("73330062002308715");
        //Example Response. Track and trace

        /*array (
          'success' => true,
          'message' => 'Track and trace data.',
          'http_code' => 200,
          'data' => 
          array (
            'consignments' => 
            array (
              0 => 
              array (
                'packages' => 
                array (
                  0 => 
                  array (
                    'trackingId' => '73330062002308715',
                    'events' => 
                    array (
                      0 => 
                      array (
                        'description' => 'Shipment ready to depart hub',
                        'status' => 'Departed Asendia facility',
                        'timestamp' => '07/10/2019 09:58:59',
                        'locationName' => 'NORWAY',
                      ),
                      1 => 
                      array (
                        'description' => 'Shipment created',
                        'status' => 'Label printed',
                        'timestamp' => '07/10/2019 09:36:55',
                        'locationName' => NULL,
                      ),
                    ),
                  ),
                  1 => 
                  array (
                    'trackingId' => '73330062002308715',
                    'events' => 
                    array (
                      0 => 
                      array (
                        'description' => 'Shipment ready to depart hub',
                        'status' => 'Departed Asendia facility',
                        'timestamp' => '07/10/2019 09:58:59',
                        'locationName' => 'NORWAY',
                      ),
                      1 => 
                      array (
                        'description' => 'Shipment created',
                        'status' => 'Label printed',
                        'timestamp' => '07/10/2019 09:36:55',
                        'locationName' => NULL,
                      ),
                    ),
                  ),
                ),
              ),
            ),
          ),
        )*/
    } catch (ScanpakValidationException $validationException) {
        print_r($validationException->getValidationErrors());
    } catch (ScanpakServerErrorException $ScanpakServerErrorException) {
        print_r([
            'message' => $ScanpakServerErrorException->getMessage(),
            'scanpak_event_id' => $ScanpakServerErrorException->getEventId()
        ]);
    } catch (ScanpakAuthorizationException $authorizationException) {
        print "You're app does not have the needed token scope";
    } catch (ScanpakAuthenticationException $ScanpakAuthenticationException) {
        print "You are not authenticated. Please check your token";
    } catch (ScanpakEndpointNotFoundException $ScanpakEndpointNotfound) {
        print $ScanpakEndpointNotfound->getMessage();
    }
```