> Caller is default client to send POST request to server. It's have configuration in config.neon which set url and host or auth server.

### Config
```
graphql:
    host: 'HOST SERVER'
    port: null
    url: 'URL'
    auth: 'AUTH SERVER'
    sections:
        pubsub:
            host: 'HOST SERVER'
            port: null
            url: 'URL'
        translations:
            host: 'HOST'
            port: null
            url: 'URL'
```
> Our system have multiple services so i add sections. With section you have to create class with name of section and namespace of graphql lib

### Sections classses
> For example let see pubsub section.
```
<?php
namespace Relisoft\GraphQL\Request;


use Nette\Http\Session;

class Pubsub extends Request
{
    public function __construct($url, $authUrl = null, Session $session)
    {
        parent::__construct($url, $authUrl, $session);
    }
}
```
> And that is just create class with namespace of lib and extend it with our main request class 👍 

### Usage in presenter
> Usage is still easy we will show us method with import annotation
```
/**
* @var Pubsub
* @inject
*/
public $graphql;
```

### Methods
> Every single class is extended from main request class so function is same.

```php
public function __construct($url,$authUrl = null, Session $session)
```

```php
public function auth($parserType = Parser::UNIVERSAL_QUERY)
public function call($query, $variables = [], $parserType)
public function headers()
public function setAutoAuth($param)
public function validResponse($response)
public function hasErros($response)
public function getClient()
public function setClient($client)
public function getAuth()
public function setAuth($auth)
public function getToken()
public function setToken($token)
public function getAppKey()
public function setAppKey($appKey)
```