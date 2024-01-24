```php
<?php
include_once 'vendor/autoload.php';

use Scanpak\Exceptions\Auth\ScanpakAuthenticationException;
use Scanpak\Exceptions\Auth\ScanpakAuthorizationException;
use Scanpak\Exceptions\ScanpakEndpointNotFoundException;
use Scanpak\Exceptions\ScanpakServerErrorException;
use Scanpak\Exceptions\ScanpakValidationException;
use Scanpak\Label;
use Scanpak\Scanpak;

$token = "Your Token Here";

$scanpak = new Scanpak($token, true, 'https:/api.scanpak.de');

$label = new Label($scanpak);
$references = ['a1'];
try {
    $responseSingle = $label->getLabelForSingleOrder('a1111');
    $responseSelected = $label->getLabelsForSelectedOrders($references);
    dump($responseSingle);
    dump($responseSelected);
} catch (ScanpakValidationException $scanpakValidationException) {
    print_r($scanpakValidationException->getValidationErrors());
} catch (ScanpakServerErrorException $scanpakServerErrorException) {
    print_r([
        'message' => $scanpakServerErrorException->getMessage(),
        'Scanpak_event_id' => $scanpakServerErrorException->getEventId()
    ]);
} catch (ScanpakAuthorizationException $authorizationException) {
    print "You're app does not have the needed token scope";
} catch (ScanpakAuthenticationException $scanpakAuthenticationException) {
    print "You are not authenticated. Please check your token";
} catch (ScanpakEndpointNotFoundException $e) {
    print $e->getMessage();
}
```

### Example Get Single Label Response Response

```php
array:6 [▼
  "headers" => array:8 [▶]
  "request" => null
  "success" => true
  "http_code" => 200
  "message" => null
  "data" => array:3 [▼
    "label_created" => true
    "label_url" => "https://Scanpak-api-petyo.s3.eu-central-1.amazonaws.com/orders/ORKkR7/38ad73e7f7d6c458887b9cee57fd837b1249e6748d0c1d3c6768939a38387dbb.pdf?X-Amz-Content-Sha256= ▶"
    "chunked_labels" => array:2 [▼
      0 => array:1 [▼
        "url" => "https://Scanpak-api-petyo.s3.eu-central-1.amazonaws.com/orders/ORKkR7/ScanpakPR-ErzwXD93ljmJLY6-0.pdf?X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Algorithm=AWS4 ▶"
      ]
      1 => array:1 [▼
        "url" => "https://Scanpak-api-petyo.s3.eu-central-1.amazonaws.com/orders/ORKkR7/ScanpakPR-ErzwXD93ljmJLY6-1.pdf?X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Algorithm=AWS4 ▶"
      ]
    ]
  ]
]
```

### Example Get Label for multiple orders Response

```php
array:6 [▼
  "headers" => array:8 [▶]
  "request" => null
  "success" => true
  "http_code" => 200
  "message" => null
  "data" => array:5 [▼
    "print" => "0"
    "format" => "pdf"
    "orders" => array:1 [▼
      "a1" => "Label was requested successfully via Asendia"
    ]
    "label_status" => "QUEUED"
    "label_url" => null
  ]
]
```