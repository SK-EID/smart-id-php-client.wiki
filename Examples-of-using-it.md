# How to use it
Here are examples of authentication with Smart-ID PHP client

## Example of configuring the client
```php
use Sk\SmartId\Client;

// Client setup. Note that these values are demo environment specific.
$client = new Client();
$client
  ->setRelyingPartyUUID( '00000000-0000-0000-0000-000000000000' )
  ->setRelyingPartyName( 'DEMO' )
  ->setHostUrl( 'https://sid.demo.sk.ee/smart-id-rp/v1/' );
```

## Example of authentication
### Getting the authentication response
```php
// Consists of country and personal identity code
$identity = new NationalIdentity( 'EE', '31111111111' );

// For security reasons a new hash value must be created for each new authentication request
$authenticationHash = AuthenticationHash::generate();

$verificationCode = $authenticationHash->calculateVerificationCode();

$authenticationResponse = $client->authentication()
  ->createAuthentication()
  ->withNationalIdentity( $identity ) // or with document number: ->withDocumentNumber( 'PNOEE-1111111111-XXXX-XX' )
  ->withAuthenticationHash( $authenticationHash )
  ->withCertificateLevel( CertificateLevelCode::QUALIFIED ) // Certificate level can either be "QUALIFIED" or "ADVANCED"
  ->authenticate();
```