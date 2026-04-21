Once the data is inside a `DataObject`, the public API is deliberately small.

## `get()`

`get()` returns the raw stored value:

```php
use GT\DataObject\DataObject;

$user = (new DataObject())
	->with("name", "Ada")
	->with("age", 27);

var_dump($user->get("name")); // "Ada"
var_dump($user->get("age"));  // 27
```

If the key does not exist, `get()` returns `null`.

## Typed getters

`DataObject` implements the `TypeSafeGetter` contract, so it provides:

- `getString()`
- `getInt()`
- `getFloat()`
- `getBool()`
- `getDateTime()`
- `getInstance()`

Example:

```php
use GT\DataObject\DataObject;

$user = new DataObject()
	->with("id", "105")
	->with("active", 1)
	->with("joined", "2024-03-01 09:30:00");

echo $user->getInt("id"), PHP_EOL;
echo $user->getBool("active") ? "yes" : "no", PHP_EOL;
echo $user->getDateTime("joined")?->format("Y-m-d"), PHP_EOL;
```

The typed getters return `null` when the key is missing or explicitly contains `null`.

## Working with nested objects

Use `getObject()` when you expect another `DataObject` of the same class:

```php
use GT\DataObject\DataObject;

$address = (new DataObject())
	->with("town", "Leeds");

$user = (new DataObject())
	->with("address", $address);

echo $user->getObject("address")?->getString("town");
```

Because `getObject()` uses `static`, it also works correctly with subclasses.

If you want a different object type, use `getInstance()`:

```php
$value = $user->getInstance("address", DataObject::class);
```

## `contains()` and `typeof()`

`contains()` tells you whether `isset()` succeeds for a key:

```php
use GT\DataObject\DataObject;

$data = new DataObject()
	->with("name", "Ada")
	->with("empty", null);

var_dump($data->contains("name"));  // true
var_dump($data->contains("empty")); // false
```

That means a key set to `null` counts as not contained. See [bug #54](https://github.com/phpgt/DataObject/issues/54).

If you need to distinguish between a missing key and a key explicitly set to `null`, use `typeof()`:

```php
var_dump($data->typeof("name"));
var_dump($data->typeof("empty"));
var_dump($data->typeof("missing"));
```

`typeof()` returns:

- primitive names such as `string`, `int`, `float`, `bool` and `null`
- the class name for objects
- `null` if the key does not exist at all

## Removing keys

`without()` is the inverse of `with()`:

```php
use GT\DataObject\DataObject;

$user = new DataObject()
	->with("name", "Ada")
	->with("email", "ada@example.com");

$publicUser = $user->without("email");
```

This is often useful when the same source data is passed to two different parts of the system but one of them should not see everything.

---

Next, move on to [[Converting]] to see how arrays, JSON and fixed-type array reads work.
