### Uniq params
> sometimes we need something send as constant and not string for this we have word list which we can extend by setting extended array into request class!

```
$request->extendUniqParams(["id","language"]);
```
> this uniq params will be parsed as constants which mean that it will be without "

### Global setup uniq params
> config

```
graphql:
    host: 
    port: null
    url: 
    auth: 
  
    uniqParams:
        - "id"
        - "something"
```

> Just add uniqParams section, automaticly will be this config extended for every section of connection