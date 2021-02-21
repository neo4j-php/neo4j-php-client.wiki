Psalm is an amazing tool to guarantee type safety. When defining your types correctly, an incredible amount of bugs are found before running any bit of code.

The full type system of psalm can be found on their [website](https://psalm.dev). But this section will go into greater detail about the templates found throughout the library. If the reader already has a good grasp of generics, this page might be completely superfluous to him/her. To others, this might seem exceedingly complex. This article is made for the latter. All code examples can also be found in the repository. 

> For the sake of brevity, all non-relevant code and documentation will be abridged within the examples.

## Intro

When browsing the code repository, you will come across something like this:

```php
/**
 * @template T
 */
interface ClientInterface
```

This means the client interface will work with a type it does not know yet. Since the type is not yet decided, we can give it any name. The standard name in this type of programming is `T`.

Almost all methods on the client interface will return this type T:

```php
/**
 * @return T
 */
public function run(string $query, iterable $parameters = [], ?string $alias = null);
```

You can see the power of a system like this. The client interface is now completely defined for any result type! This is what makes it possible to have strictly type-checked, arbitrarily defined result formats.

This is what brings us to the next point. There needs to be some system in place to deduce the actual type through static analysis to have strict typing. And as it so happens, there is! Because these templated types can be passed around a lot, we will follow the 'flow' of these types until we find a case where the actual type is passed as a template parameter. Strap in because it can get pretty convoluted at times.

When the client implements the interface, it needs to provide a type for the interface's parameter T.

```php
/**
 * @template T
 * @implements ClientInterface<T>
 */
final class Client implements ClientInterface
```

And as you can see, the client does define a type! Another template! This type of forwarding happens a lot in generic programming but don't fear! The solution is in sight. The client is not marked as abstract. This means that whatever happens, this class must define a type. Otherwise, the type cannot be decided during static analysis.

There is only one place where a template argument can still be defined when you see this construct: the constructor! (pun intended)

```php
/**
 * @param FormatterInterface<T>        $formatter
 */
public function __construct(Map $connectionPool, string $defaultConnectionAlias, FormatterInterface $formatter)
```

BOOM. The template argument can be found within the provided formatter. This is why it is possible to create custom formatters and have them statically typed. They are the ones that will dictate what result will come out of all the queries sent through the client.

Lets look at the formatted interface:

```php
/**
 * @template T
 */
interface FormatterInterface {
    /**
     * @return T
     */
    public function formatBoltResult(array $meta, array $results, Bolt $bolt);

    /**
     * @return Vector<T>
     */
    public function formatHttpResult(ResponseInterface $response, array $body): Vector
}
```

Voila, the Bolt or HTTP driver's specific results come in, a homogenized result comes out. The Http result is forced to return a Vector of the result as the HTTP driver sends multiple queries at once, while the bolt driver does not.

To get an actual implementation of this, we need to look no further than the basic formatted.

```php
/**
 * @implements FormatterInterface<Vector<Map<string, scalar|array|null>>>
 */
final class BasicFormatter implements FormatterInterface
```

Here we are! When using a basic formatter, the result will always be a vector of rows, defined as a Map with string keys holding scalar, array or null values.

We are almost there. The only thing left to find is a place where all this logic gets wired together. What better place to look than the class responsible for creating the client?

When looking at the ClientBuilder you will see this in its create method:

```php
/**
 * @return ClientBuilder<Vector<Map<string, scalar|array|null>>>
 */
public static function create(): ClientBuilder
{
    return new self(new Map(), null, new BasicFormatter(), 'LaudisNeo4j/'.ClientInterface::VERSION);
}
```

It uses the basic formatter and takes over the type it provides. Because the ClientBuilder and Client are both immutable, everything can be statically deduced from this point onward.

When building the client:

```php
/**
 * @return ClientInterface<T>
 */
public function build(): ClientInterface
{
    return new Client($this->connectionPool, $default, $this->formatter);
}
```

And when changing formatters:

```php
/**
 * @template U
 *
 * @param FormatterInterface<U> $formatter
 *
 * @return ClientInterface<U>
 */
public function withFormatter(FormatterInterface $formatter): ClientInterface
{
    return new self($this->connectionPool, $this->defaultConnectionAlias, $formatter);
}
```

Hopefully, this sheds some light on the typing structure in the client and psalm in general.
