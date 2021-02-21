Each connection is highly configurable. When using the client builder, you can provide a configuration every time you add a connection.

```php
$client = Laudis\Neo4j\ClientBuilder::create()
    ->addHttpConnection('default', 'http://neo4j:password@localhost', HttpConfig::create()->withDatabase('foo'))
    ->addBoltConnection('backup', 'bolt://neo4j:password@localhost', BoltConfig::create()->withAutoRouting(true))
    ->build();
```

Every configuration value can also be lazyly evaluated. This can be done by wrapping the value inside a callable:

```php
$config = HttpConfig::create()->withDatabase(static fn() => 'foo');
```

Furthermore, all configuration objects are immutable. Don't forget to keep track of the newly created config when changing it!
```php
$config = HttpConfig::create();
$config->withDatabase('foo'); // Will do nothing!
$config = $config->withAutoRouting(true); // Works like a charm.
```


## Common configuration

The common configuration is interchangeable between HTTP and Bolt. Even though this is an interface, both HttpConfig and BoltConfig implement it:

```php
use Laudis\Neo4j\Network\Bolt\BoltConfig;
use Laudis\Neo4j\Network\Http\HttpConfig;

$boltConfig = BoltConfig::create()->withDatabase('a')->withAutoRouting(true);
$httpConfig = HttpConfig::create()->mergeConfig($boltConfig); // will now also have autorouting and work on database a
```

## HTTP configuration

As already noted in the installation section, HTTP works on top of a PSR implementations. The HTTP protocol requires [psr-7](https://www.php-fig.org/psr/psr-7/), [psr-17](https://www.php-fig.org/psr/psr-17/) and [psr-18](https://www.php-fig.org/psr/psr-18/) implementations. The default way the configuration object works is by using the excellent [`php-http/discovery`](https://github.com/php-http/discovery) package.

If you decide to roll your own implementation, you can add them through the configuration:

```php
$httpConfig = HttpConfig::create()->withClient(static function () {
    return new MyCustomHttpClient();
})->withRequestFactory(static function () {
    return new MyCustomRequestFactory();
})->withStreamFactory(static function () {
    return new MyCustomStreamFactory();
});
```
The HTTP API also exposes a JOLT API. This is a direct graph representation in JSON and is specified [here](https://neo4j.com/docs/http-api/current/actions/result-format/#_jolt). The client can work with this format when using the config like this:

```php
$config = HttpConfig::create()->withJolt(JoltMode::STRICT());
```

The JoltMode has three types: strict, sparse and off. Off is self-explanatory and the difference between strict and space can be found on the [neo4j page](https://neo4j.com/docs/http-api/current/actions/result-format/#_jolt).

## Bolt configuration

Bolt only has a single extra configuration value: SSL context options. These options are passed to the `stream_context_create` function and are can thusly be referred to [here](https://www.php.net/manual/en/context.ssl.php)

```php
$config = BoltConfig::create()->withSslContextOptions(['cafile' => 'mysupersecretca']);
```