Once installed, you can start using the client!

The de facto way of initializing a client is with the client builder. Within this library, immutability is a theme. This makes reasoning about the driver very easy as you are guaranteed nothing will change once you hold a reference to a client.

Here is a standard example:

```php
$client = \Laudis\Neo4j\ClientBuilder::create()
    ->addHttpConnection('backup', 'http://neo4j:password@localhost')
    ->addBoltConnection('default', 'bolt://neo4j:password@localhost')
    ->setDefaultConnection('default')
    ->build();
```

It should be fairly obvious what is happening here:

When building a client, you create connections. These connections can be either HTTP or bolt. The first argument is their alias or name, the second argument is their URL. Keep in mind this URL needs to be valid! If the URL is invalid, an `\InvalidArgumentException` will be thrown immediately! If the URL is not reachable, the error will only happen once you try to connect to it. These exceptions are driver-specific and are not defined within the client.

The client can have a default connection. If you don't explicitly define a default connection, the first added connection will be the default. The default connection will become relevant in the running comm

