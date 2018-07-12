## Mutation
> How to create body for post ? Use an array!
```php
$body = [
    "cmd" => "addOrUpdateTranslation",
    "key" => "t",
    "params" => [
        "key" => $one["key"],
        "value" => $one["value"],
        "language" => $one["language"],
    ]
];
```
> Will create:
```
mutation {
  addOrUpdateTranslation(t: {key: "some key", value: "some value", language: CZ})
}

```
> And in side of PHP? 
```
$body = [
    "cmd" => "addOrUpdateTranslation",
    "key" => "t",
    "params" => [
        "key" => "some key",
        "value" => "some value",
        "language" => "CZ",
    ]
];
$parser = new \Relisoft\GraphQL\Parser\Parser(\Relisoft\GraphQL\Parser\Parser::UNIVERSAL_SETTER,$body);
print($parser->render());
```

### You can use multiple keys!
> With this code:
```
$body = [
    "cmd" => "addOrUpdateTranslation",
    "key" => ["t","id"],
    "params" => [
        "t" => [
            "key" => "some key",
            "value" => "some value",
            "language" => "CZ",
        ],
        "id" => 5
    ]
];
$parser = new \Relisoft\GraphQL\Parser\Parser(\Relisoft\GraphQL\Parser\Parser::UNIVERSAL_SETTER,$body);
print($parser->render());
```

> You get:

```
mutation {
  addOrUpdateTranslation(t: {key: "some key", value: "some value", language: CZ}, id: 5)
}

```

## Simple query
### And what about get?
> Easy! You just change paramter in Parser constructor!

```
$body = [
    "cmd" => "getTranslation",
    "params" => [
        "key",
        "value",
        "language",
    ]
];
$parser = new \Relisoft\GraphQL\Parser\Parser(\Relisoft\GraphQL\Parser\Parser::UNIVERSAL_GETTER,$body);
print($parser->render());
```

> And you will get:

```
{
  getTranslations {
    key
    value
    language
  }
}

```

## Query with parameters
> If you want to query something with parameters, something like token generation for example.

```php
$body = [
    "cmd" => "jwt",
    "key" => "appKey",
    "params" => [
        "appKey" => "some string",
        "" => [
            "body"
        ]
    ]
];
$parser = new \Relisoft\GraphQL\Parser\Parser(\Relisoft\GraphQL\Parser\Parser::UNIVERSAL_QUERY,$body);
print($parser->render());
```
> And you will get

```php
{
  jwt(appKey: "some string") {
    body
  }
}

```

### Mutation with selection
```
$body = [
    "cmd" => "emitPublicEventForAll",
    "key" => "event",
    "params" => [
        "event" => [
            "eventName" => "TRANSLATION",
            "type" => "Changed",
        ],
        "selection" => [
            "eventName",
            "type"
        ]
    ]
];
$parser = new \Relisoft\GraphQL\Parser\Parser(\Relisoft\GraphQL\Parser\Parser::UNIVERSAL_SETTER_SELECTION,$body);
```
> Will return:
```
mutation {
    emitPublicEventForAll(
        event: {
                eventName: TRANSLATION
                type: Changed
        }
    ){
             eventName
             type
    }
}
```
