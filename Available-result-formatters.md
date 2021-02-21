### Introduction

As been hinted to in previous articles, the result format is a central part of the neo4j client. It allows complete creative freedom to how we wish to represent our results. In later sections, we will explain how to write your own result formatted, but for now, we will show the available formatters provided by the client.

### Choosing a formatter

In a way, the three provided formatters are extensions of one another. The basic formatted only return actual results in the form of classic PHP arrays. It's simple, convenient and intuitive. The OGM formatter stands for Object Graph Map formatter and takes this one step further and directly maps to types found in Cypher translated to PHP classes. Finally, the graph formatter will do much work to build the OGM result to an actually linked graph, traversable and searchable.

When it comes to memory and CPU usage, the basic formatter is the cheapest, then the OGM and finally the graph formatter. On the other hand, a graph format can be converted to an OGM format, and an OGM format can be converted to a basic format, but never the other way around. In short, the default is the easiest and fastest, but you can easily swap the formats to your domain needs.

### Basic Formatter

The basic formatter is explained [here](https://github.com/laudis-technologies/neo4j-php-client/wiki/Standard-result-format)

### OGM Formatter

The OGM formatter stands for Object Graph Map formatted and provides a class for every type found within cypher. These types can be found [here](https://neo4j.com/docs/cypher-manual/current/syntax/values/). Their respective classes can be found in the namespace `\Laudis\Neo4j\OGM`. The classes have the same name as their cypher counterparts but in [PascalCase](https://techterms.com/definition/pascalcase). The results will still be wrapped in the same `\Ds\Vector`, and `\Ds\Map` structure found in the basic formatted. There are still rows of results being returned, after all.

### Graph Formatter

The Graph formatted essentially wires the OGM together to build an actually directed graph. This means the `\Ds\Vector` and `\Ds\Map` structure will be consolidated in a single `Lauds\Neo4j\Graph` object. The API is not fully set in stone but will be something like this:

```php
$client = $clientBuilder->withGraph($client);
$graph = $client->run('MATCH (x:Article) - [:ContainsReferenceTo] -> (y:Article)');

$node = $graph->enter(HasLabel::create('Article')->and(HasAttribute::create('slug', 'neo4j-is-awesome')))->first();

foreach ($node->relationships() as $relationship) {
    if (!$relationship->endNode()->relationships()->isEmpty()) {
        echo 'multi level path detected' . "\n";
    }
}
```

### Statistics formatter

The statistics of each query can be exposed to the results. This formatter returns a `StatementStatistics` object for every query, which can be used to query everything to the nodes affected to the system updates the query affected.

### Combined formatter

To provide maximum flexibility, all formatters can be combined. This means you can request a super result returning all formats at once. In reality, this will probably be used to return a format in combination with the statistics:

```php
$client = $client->withFormatter(new CombinedFormatter([
    'results' => new BasicFormatter(), 
    'stats' => new StatisticsFormatter()
]);
```

The results will now have their formats combined:

```php
$result = $client->run('CREATE (x:X) RETURN x');

echo $result['results']->count(); // will echo 1
echo $result['stats']->getNodesCreated(); // will echo 1
```

### ErrorToFalse formatter

The error formatter uses the decorator pattern to decide how to handle errors. As a standard, errors will be thrown from the drivers and the client and immediately travel up to the stack. 

The error formatted transforms the exceptions to false:

```php
$handler = new ErrorToFalseFormatter();
$client = $client->withFormatter($handler);

$result = $client->run('gobbeldigook');

echo $result //echos false
$handler->getErrors(); // Returns the error;
```

### Promise Formatter

The result can also be returned in the form of an A+ promise.

```php
$client = $client->withFormatter(new PromiseFormatter());

$result = $client->run('gobbeldigook')
    ->then(static fn ($result) => true, static fn ($error) => false)
    ->wait()
;

echo $result; // echos false
```
