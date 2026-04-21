This page focuses on `DataObjectBuilder`, which turns existing PHP data into immutable `DataObject` instances.

## Building from associative arrays

Use `fromAssociativeArray()` when the source data is an array of key/value pairs:

```php
use GT\DataObject\DataObjectBuilder;

$builder = new DataObjectBuilder();
$order = $builder->fromAssociativeArray([
	"id" => 501,
	"status" => "packed",
	"customer" => [
		"name" => "Ada",
		"email" => "ada@example.com",
	],
]);
```

In the example above:

- `id` and `status` stay as scalar values
- `customer` becomes a nested `DataObject`

If a value is an indexed array, it remains an array:

```php
$order = $builder->fromAssociativeArray([
	"items" => [
		["sku" => "A1"],
		["sku" => "B2"],
	],
]);
```

Each associative array inside the indexed `items` array is converted into a `DataObject`.

## Building from objects

Use `fromObject()` when the source is a plain PHP object:

```php
$source = new StdClass();
$source->id = 501;
$source->customer = new StdClass();
$source->customer->name = "Ada";
$order = $builder->fromObject($source);
```

Nested objects are converted into nested `DataObject` instances.

If an object property contains an indexed array, the array stays an array. Any object elements inside that array are converted recursively.

## Empty arrays

Empty arrays are preserved in both builder methods:

```php
$settings = $builder->fromAssociativeArray([
	"enabled" => true,
	"flags" => [],
]);

var_dump($settings->getArray("flags")); // []
```

## Builder exceptions

The builder deliberately keeps the source shape consistent.

`fromObject()` expects objects and indexed arrays. If it finds an associative array inside an object structure, it throws `AssociativeArrayWithinObjectException`.

`fromAssociativeArray()` expects associative arrays and indexed arrays. If it finds an object directly inside an associative array structure, it throws `ObjectWithinAssociativeArrayException`.

These exceptions both extend `BuilderException`, which extends `DataObjectException`.

## Using your own subclass

`fromObject()` accepts an optional class name as its second argument:

```php
use GT\DataObject\DataObject;

class UserData extends DataObject {}

$source = new StdClass();
$source->name = "Ada";
$source->profile = new StdClass();
$source->profile->city = "Leeds";

$user = $builder->fromObject($source, UserData::class);
```

The root object and any nested objects built from that source will use `UserData`.

This custom-class option is only available on `fromObject()`. `fromAssociativeArray()` always returns `DataObject`.

---

Next, continue with [[Reading]] to see how values are read safely once the data is inside a `DataObject`.
