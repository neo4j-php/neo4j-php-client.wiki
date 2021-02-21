## Introduction

In the neo4j php client, flexibility is a major concern. The drivers process the way results are ultimately configurable. In later sections of the wiki, we will explain all formats provided by the driver and a way of developing your own format.

Even though the client is highly configurable, the standard format is probably good enough for 90% of the use cases.

## Php-ds

The result uses the [php-ds](https://www.php.net/manual/en/book.ds.php) library. These data structures are competent, flexible and fast. It furthermore provides a consistent interface and works seamlessly with other iterables. However, to get the full power of them, you will need to [install the extension](https://www.php.net/manual/en/ds.installation.php). If you do not care for this, a polyfill is provided.

The way the results work is strictly typed by psalm, but if you want to have an overview of the structure, here it is:

The `run()` and `runStatement` returns a `\Ds\Vector` which contains a `\Ds\Map`. It essentially means that every result row is represented by a hashmap of key-value pairs. The values within the map are scalar an array or null. Actions speak louder than words, so here are some examples:

```php
$results = $client->run(<<<'CYPHER'
UNWIND range(0, 4) AS index
RETURN index, {x: index, y: 'test'} as object
<<<CYPHER');

foreach ($results as $result) {
    echo $result->get('index') . ':' . $result->get('object')['y'] . ' '; // echos 0:test 1:test 2:test 3:test 4:test
}

echo $results->count(); //echos 5
```

The `runStatements` method takes this one step further by wrapping the results in another vector, where every index represents the result of the corresponding queries in order.

```php
$cypherResults = $client->runStatements([
   new Statement('UNWIND range(0, 4) as index RETURN index'),
   new Statement('MERGE (x:X {x: "x"})')
]);

echo $cypherResults->first()->count(); // echos 5
echo $cypherResults->last()->count(); // echos 0
```

