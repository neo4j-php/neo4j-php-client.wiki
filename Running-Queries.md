Once you have your [client built](https://github.com/laudis-technologies/neo4j-php-client/wiki/Building-the-client), you can now use it to run all of your queries!

### Sending a cypher query

Sending a query is done by sending the cypher with optional parameters and a connection alias.

```php
$client->run(
    'MERGE (user {email: $email})', //The query is a required parameter
    ['email' => 'abc@hotmail.com'],  //Parameters can be optionally added
    'backup' //The default connection can be overridden
);
```

The parameters can be any iterable object. The connection alias can be used to run the query over a connection which is not the default.

You can also use statement objects to run queries:

```php
use Laudis\Neo4j\Databags\Statement;

$statement = new Statement('MERGE (user {email: $email})', ['email' => 'abc@hotmail.com']);
$client->runStatement($statement, 'default');
```

Running multiple queries is also a piece of cake:

```php
use Laudis\\Neo4j\\Databags\\Statement;

$results = $client->runStatements([
    Statement::create('MATCH (x) RETURN x LIMIT 100'),
    Statement::create('MERGE (x:Person {email: $email})', ['email' => 'abc@hotmail.com'])
]);
```

The statements just need to be wrapped in any iterable.

### Differentiating between parameter type

Cypher has lists and maps. This notion can be problematic as the standard php arrays encapsulate both. When you provide an empty array as a parameter, it will be impossible to determine if it is an empty list or map.

The `ParameterHelper` class is the ideal companion for this:

```php
use Laudis\Neo4j\ParameterHelper;

$client->run('MATCH (x) WHERE x.slug in $listOrMap RETURN x', ['listOrMap' => ParameterHelper::asList([])]); // will return an empty set
$client->run('MATCH (x) WHERE x.slug in $listOrMap RETURN x', ['listOrMap' => ParameterHelper::asMap([])]); // will error
$client->run('MATCH (x) WHERE x.slug in $listOrMap RETURN x', ['listOrMap' => []]); // will error
```

This helper can also be used to make intent explicit.

### Transactions

The `openTransaction` method will start a transaction over the relevant connection.

```php
use Laudis\Neo4j\Databags\Statement;

$tsx = $client->openTransaction(
    // This is an optional set of statements to execute while opening the transaction
    [Statement::create('MERGE (x:Person({email: $email})', ['email' => 'abc@hotmail.com'])],
    'backup' // This is the optional connection alias
);
```

> Note that `openTransaction` only returns the transaction object, not the results of the provided statements.

The transaction can run statements just like the client object as long as it is still open.

```php
$result = $tsx->run('MATCH (x) RETURN x LIMIT 100');
$result = $tsx->runStatement(Statement::create('MATCH (x) RETURN x LIMIT 100'));
$results = $tsx->runStatements([Statement::create('MATCH (x) RETURN x LIMIT 100')]);
```

They can be committed or rolled back at will:

```php
$tsx->rollback();
```

```php
$tsx->commit([Statement::create('MATCH (x) RETURN x LIMIT 100')]);
```

### Transaction/Client Tip

Because the transaction and client have the same api to run queries, except for the connection alias, they can be interchangeable. The example uses PHP8 features and [psalm](https://psalm.dev/).

```php
use Laudis\Neo4j\Contracts\ClientInterface;
use Laudis\Neo4j\Contracts\TransactionInterface;

/**
 * @template T
 */
final class AgnosticRepository {
    /**
     * AgnosticRepository constructor.
     * @param ClientInterface<T>|TransactionInterface<T> $tsx
     */
    public function __construct(private ClientInterface|TransactionInterface $tsx)
    {
    }

    /**
     * @return T
     */
    public function load(int $id): mixed 
    {
        return $this->tsx->run('MATCH (x:X {id: $id}) RETURN x LIMIT 1', compact('id'));
    }
   
    public function __destruct()
    {
        // This autocommit is probably not the best idea but it is here as an example :)  
        if ($this->tsx instanceof TransactionInterface) {
            $this->tsx->commit();
        }
    }
}
```

This way you can use Dependency Injection to determine wether the actions running over the the repository will be in the form of a transaction or a 

### Quick IDE integration tip

If your ide understands the Cypher language (eg phpstorm with [graph database support](https://plugins.jetbrains.com/plugin/8087-graph-database-support)), it can be configured to recognize it with HEREDOC notation. It makes integrating your dev environment with a database a breeze:

```php
$statement = new Statement(<<<'CYPHER'
MATCH (x:Person {name: $name}) RETURN x
CYPHER, ['name' => 'John Doe']);
```