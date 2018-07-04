# Syntax parser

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