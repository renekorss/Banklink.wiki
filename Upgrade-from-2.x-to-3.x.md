## Breaking changes
- Dropped support for PHP 5.6 and 7.0. Minimum PHP 7.1 is required.
- Renamed `RKD\Banklink\Krediidipank` to `RKD\Banklink\EE\CoopPank`
- Renamed `RKD\Banklink\Danskebank` to `RKD\Banklink\EE\Danskebank`
- Renamed `RKD\Banklink\Estcard` to `RKD\Banklink\EE\Estcard`
- Renamed `RKD\Banklink\LHV` to `RKD\Banklink\EE\LHV`
- Renamed `RKD\Banklink\Liisi` to `RKD\Banklink\EE\Liisi`
- Renamed `RKD\Banklink\Nordea` to `RKD\Banklink\EE\Nordea`
- Renamed `RKD\Banklink\SEB` to `RKD\Banklink\EE\SEB`
- Renamed `RKD\Banklink\Swedbank` to `RKD\Banklink\EE\Swedbank`

## Added support
- Pocopay (`RKD\Banklink\EE\Pocopay`)
- Luminor (`RKD\Banklink\EE\Luminor`)

### Custom data

    // You can add custom request data and/or override request data
    // Optional
    $request = $bankInstance->getPaymentRequest(123453, 150, 'Test makse', 'EST', 'EUR', [
        'VK_REF' => 'my_custom_reference_number', // Override reference number
        'INAPP' => true // Pocopay specific example
    ]);