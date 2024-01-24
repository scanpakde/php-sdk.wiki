```php
use Scanpak\Orders\Order;
use Scanpak\Orders\OrderItem;
use Scanpak\Scanpak;

$token = 'YOUR APP TOKEN';
$testMode = true;
$urls = Scanpak::APP_URLS;
//Example Response App urls

    /*array:3 [▼
      "live_env" => "https://api.scanpack.de/"
      "dev_env" => "https://test-api.scanpak.de/"
      "stage_env" => "https://stage-api.scanpak.de/"
    ]
    */
$url = $urls['dev_env'];

$scanpak = new Scanpak($token, $testMode, $url);

$order = new Order();

//The Receiver Data
$order->setReceiverFirstName("John");
$order->setReceiverLastName("Doe");
$order->setReceiverAddress("bul.Chermerna 4");
$order->setReceiverEmail("john_doe@scanpak.de");
$order->setReceiverMobile("00359877111111");
$order->setReceiverCity("Sofia");
$order->setReceiverProvince("Sofia");
 // required when receiver country - China
$order->setReceiverDistrict($order['receiver_district']);
// required when receiver country - China
$order->setReceiverIdentificationNumber($order['receiver_personal_identification_number'])
$order->setReceiverZipCode(1000);
$order->setReceiverCountryCode("BG");
//additional client reference
$order->setClientReference("test-1234");
$order->setBillingAddressSameAsShipment();
    
//HEADS UP !!!
$myUniqueReference = md5($myOrder['id'); // You must provide unique reference to scanpak. It does not matter how you are gonna create it. It's totally up to you. It must be UNIQUE!!! Improvise :) P.S There is validation on our side also
$order->setReference($myUniqueReference);

// You will be provided for the suitable rate id. In the near future there will be a method and you will be able to fetch them based on your request;
$order->setShippingRateId("96vyGZ");

$payFromWallet = true; // If you set this to false, Scanpak will return redirect url where you should redirect your customer for the payment of the shipment. Otherwise Scanpak will deduct the amount of the shipment from your company wallet
$order->setPayFromWallet($payFromWallet)

$items = [
    [
        'name' => 'Man Shoes', // required
        'ean' => '1232131212', // optional
        'price' => 50.00, // float. required This is the price for SINGLE item
        'quantity' => 1, // int/float required This is the quantity shipped.
        'weight' => 3.21, // float required The weight of the SINGLE item
        'sku' => 'My Shop Item Id' // You can put your Item ID here for instance.
    ]
];

foreach ($items as $item) {
    $orderItem = new OrderItem();
    $orderItem->setName($item['name']);
    $orderItem->setEan($item['ean']); 
    $orderItem->setPrice($item['price']);
    $orderItem->setQuantity($item['quantity']);
    $orderItem->setWeight($item['weight']);
    $orderItem->setSku($item['sku']);

    try {
        $order->setOrderItem($orderItem);
    } catch (TypeError $error) {
        print $error->getMessage();
    }
}

// Here we do the actual order

try {
    $response = scanpak->setOrder($order)->sendOrder();
    
    //Example Response. Keep in mind the reference will be yours this is just for testing.
    /*array:6 [▼
      "headers" => array:9 [▼
        "Server" => array:1 [▶]
        "Content-Type" => array:1 [▶]
        "Transfer-Encoding" => array:1 [▶]
        "Connection" => array:1 [▶]
        "Cache-Control" => array:1 [▶]
        "Date" => array:1 [▶]
        "X-Frame-Options" => array:1 [▶]
        "X-XSS-Protection" => array:1 [▶]
        "X-Content-Type-Options" => array:1 [▶]
      ]
      "request" => null
      "success" => true
      "http_code" => 201
      "message" => "Order received successfully."
      "data" => array:8 [▼
        "id" => "QR8V6K"
        "scanpak_reference" => "SCANPAK-fc6137c0-238f-4f2c-aaae-d63376a20a3b"
        "reference" => "89120"
        "status" => "Queued"
        "urls" => {#136 ▶}
            "labels_scheduled_for_creation" => true
        "labels_scheduled_creation_time" => "2019-08-30 16:51:39"
        "created_at" => "2019-08-30 16:51:29"
      ]
    ]*/
} catch (TypeError $error) {
    print $error->getMessage();
} catch (ScanpakValidationException $scanpakValidationException) {
    print_r($scanpakValidationException->getValidationErrors());
} catch (ScanpakServerErrorException $scanpakServerErrorException) {
    print_r([
        'message' => $scanpakServerErrorException->getMessage(),
        'scanpak_event_id' => $scanpakServerErrorException->getEventId()
    ]);
} catch (ScanpakAuthorizationException $authorizationException) {
    print "You're app does not have the needed token scope";
} catch (ScanpakAuthenticationException $scanpakAuthenticationException) {
    print "You are not authenticated. Please check your token";
}
```