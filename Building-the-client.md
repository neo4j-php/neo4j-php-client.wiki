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

It should be fairly obvious what is happening here. All available methods on the client builder are explained below:

### Adding connections

When building a client, you add connection configurations to connection pools. These configurations can be either HTTP (`addHttpConnection`) or bolt (`addBoltConnection`). The first argument is their alias or name, and the second argument is their URL.

> Keep in mind this URL needs to be valid! A valid URL is one that can be parsed by the [`parse_url` function](https://www.php.net/manual/en/function.parse-url.php). If the URL is invalid, an `\InvalidArgumentException` will be thrown immediately! If the URL is not reachable, the error will only happen once you try to connect to it. These exceptions are driver-specific and are not defined within the client. Connections are lazily initialized, so the error might happen later in your application once you try and run a query over the misconfigured connection.

As a final argument, you can provide custom configuration injections to fine-tune the behaviour. Information about this can be found in the [configuration]() section.

### Default connection

The client has a default connection. The default can be defined with the `setDefaultConnection` method. If you don't explicitly define a default connection, the first added connection will be the default. The default connection will become relevant in the [sending cypher queries]() section.

### Setting the user agent

As the default, the user agent will be `LaudisNeo4j/<version>`. If this behaviour is undesirable, the `setUserAgent` can be used to change the value.

```php
$client = \Laudis\Neo4j\ClientBuilder::create()
    ->addBoltConnection('main', 'bolt://neo4j:password@core')
    ->setUserAgent('MyApp/2.0 (X11; Linux x86_64)')
    ->build();
```

### Changing the result format

The result format can be manipulated with custom formatters, configured with the `setFormatter` method. This is relevant in the [configuring result format]() section.

```php
$client = \Laudis\Neo4j\ClientBuilder::create()
    ->addBoltConnection('main', 'bolt://neo4j:password@core')
    ->setFormatter(new OGMFormatter())
    ->build();
```

### Building the client

Once you try and build the client, two additional checks will occur. One where the client will check if there are any connections at all and one where the default connection is actually one that exists in the pool. If these checks pass, you will unleash the full power of the client!

Good luck!
