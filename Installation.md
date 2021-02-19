Thanks to composer, installation is a breeze:

```bash
composer require laudis/neo4j-php-client
```

The client has two drivers: HTTP and bolt. The bolt driver runs on top of the [stefanak-michal/bolt](https://github.com/stefanak-michal/Bolt) package. This is a direct dependency of the client.

The HTTP driver, on the other hand, only works with PSR interfaces. This means you will have to provide your own HTTP PSR implementations. If this information is new to you or you don't have a preference on this, you can install these amazing libraries to have everything working correctly:

```bash
composer require nyholm/psr7 nyholm/psr7-server kriswallsmith/buzz
```

If you do not plan on using the HTTP protocol, you don't even need to install these libraries!