# How to use it
Here are examples of authentication with Smart-ID PHP client

## Make it available for your application
```php
require_once __DIR__ . '/vendor/autoload.php';
```

## Example of configuring the client
```php
use Sk\SmartId\Client;
use Sk\SmartId\Exception\SmartIdException;
use Sk\SmartId\Api\Data\NationalIdentity;
use Sk\SmartId\Api\Data\AuthenticationHash;
use Sk\SmartId\Api\Data\CertificateLevelCode;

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
$identity = new NationalIdentity( 'EE', '10101010005' );

// For security reasons a new hash value must be created for each new authentication request
$authenticationHash = AuthenticationHash::generate();

$verificationCode = $authenticationHash->calculateVerificationCode();

try
{
  $authenticationResponse = $client->authentication()
    ->createAuthentication()
    ->withNationalIdentity( $identity ) // or with document number: ->withDocumentNumber( 'PNOEE-10101010005-Z1B2-Q' )
    ->withAuthenticationHash( $authenticationHash )
    ->withCertificateLevel( CertificateLevelCode::QUALIFIED ) // Certificate level can either be "QUALIFIED" or "ADVANCED"
    ->authenticate();
}
catch (SmartIdException $e) {
  // Handle exception (more on exceptions in "Handling intentional exceptions")
}
```

> **Note** that `verificationCode` should be displayed on the web page or some sort of web service, so that the person signing through the Smart-ID mobile app can verify if the verification code displayed on the phone matches with the one shown on the web page.

In addition to national identity there is also possibilty to authenticate with document number:
```php
$documentNumber = 'PNOEE-10101010005-Z1B2-Q';

$authenticationHash = AuthenticationHash::generate();

$verificationCode = $authenticationHash->calculateVerificationCode();

try
{
  $authenticationResponse = $client->authentication()
    ->createAuthentication()
    ->withDocumentNumber( $documentNumber )
    ->withAuthenticationHash( $authenticationHash )
    ->withCertificateLevel( CertificateLevelCode::QUALIFIED )
    ->authenticate();
}
catch (SmartIdException $e) {
  // Handle exception (more on exceptions in "Handling intentional exceptions")
}
```

### Getting the authentication response (manually)
#### Requesting sessionId separately
```php
// Consists of country and personal identity code
$identity = new NationalIdentity( 'EE', '10101010005' );

// For security reasons a new hash value must be created for each new authentication request
$authenticationHash = AuthenticationHash::generate();

$verificationCode = $authenticationHash->calculateVerificationCode();

try
{
  $sessionId = $client->authentication()
    ->createAuthentication()
    ->withNationalIdentity( $identity ) // or with document number: ->withDocumentNumber( 'PNOEE-10101010005-Z1B2-Q' )
    ->withAuthenticationHash( $authenticationHash )
    ->withCertificateLevel( CertificateLevelCode::QUALIFIED ) // Certificate level can either be "QUALIFIED" or "ADVANCED"
    ->startAuthenticationAndReturnSessionId();
}
catch (SmartIdException $e) {
  // Handle exception (more on exceptions in "Handling intentional exceptions")
}
```

#### Requesting authentication response with sessionId and authenticationHash/signableData
```php
$authenticationResponse = null;

try
{
  for ( $i = 0; $i <= 10; $i++ )
  {
    $authenticationResponse = $this->client->authentication()
        ->createSessionStatusFetcher()
        ->withSessionId( $sessionId )
        ->withAuthenticationHash( $authenticationHash )
        ->withSessionStatusResponseSocketTimeoutMs( 10000 )
        ->getAuthenticationResponse();

    if ( !$authenticationResponse->isRunningState() )
    {
      break;
    }
    sleep( 5 );
  }
}
catch (SmartIdException $e) {
  // Handle exception (more on exceptions in "Handling intentional exceptions")
}
```

### Validating the authentication response
```php
use Sk\SmartId\Api\AuthenticationResponseValidator;

$authenticationResponseValidator = new AuthenticationResponseValidator();
$authenticationResult = $authenticationResponseValidator->validate( $authenticationResponse );
// authentication validity result
$isValid = $authenticationResult->isValid();

// When the result is not valid then the reason(s) for invalidity are obtainable like this:
$errors = $authenticationResult->getErrors();
```

`AuthenticationResponseValidator` accepts path to the location, where directory with trusted certs is located.

Example path to resource directory: `$resourceLocation = '/path/to/resource';` where it will look for directory named `trusted_certificates` and read certs from there. If no path is specified it will take trusted certs, that are provided by client itself. They are located at `src/resources/trusted_certificates`

## Test accounts
[Test accounts for automated testing](https://github.com/SK-EID/smart-id-documentation/wiki/Environment-technical-parameters#test-accounts-for-automated-testing)

[[Next (Handling intentional exceptions) ►|Handling intentional exceptions]]