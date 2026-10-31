Welcome to the datastore wiki!
## Class: `Nether\Datastore`

```php
public function
__Construct(iterable Input):
mixed
```

No info provided.

--------


```php
public function
Import(iterable Input):
static
```

Populate the internal dataset with the specified data.

--------


```php
public function
Load(string Filename):
static
```

Populate the internal dataset from a file on disk (.json or .phson).

--------


```php
public function
Export(void):
array
```

Return the internal dataset array.

--------


```php
public function
Write(string Filename):
static
```

Write this dataset to a file on disk (.json or .phson).

--------


```php
public function
IsEmpty(void):
bool
```

Check if the dataset has had anything put into it.

--------


```php
public function
IsList(void):
bool
```

Check if this dataset is a "list" meaning cleanly numerically indexed.

--------


```php
public function
Count(void):
int
```

Get how many items are in this dataset.

--------


```php
public function
Has(string|int Key):
bool
```

Check if a key exists in the dataset.

--------


```php
public function
Get(string|int Key, mixed Default):
mixed
```

Retrieve a key-value if it exists, otherwise return default value.

--------


```php
public function
Define(string|int Key, mixed Value):
static
```

Set a key-value only if the key does not already exist.

--------


```php
public function
Set(string|int Key, mixed Value):
static
```

Set a specific key-value.

--------


```php
public function
Unset(string|int Key):
static
```

Unset a specific key-value.

--------


```php
public function
Clear(void):
static
```

Empty the entire dataset.

--------


```php
public function
Copy(void):
static
```

Perform a shallow copy of the dataset.

--------


```php
public function
Shuffle(void):
static
```

Sort the dataset by its keys.

--------


```php
public function
SortByKey(?callable Func):
static
```

Sort the dataset by its keys.

--------


```php
public function
SortByValue(?callable Func):
static
```

Sort the dataset by its values.

--------


```php
public function
Push(mixed Value):
static
```

Push a new item onto the end of the dataset.

--------


```php
public function
Pop(void):
mixed
```

Pop an item off the end of the dataset.

--------


```php
public function
PushFirst(mixed Value):
static
```

Push a new item onto the start of the dataset.

--------


```php
public function
PopFirst(void):
mixed
```

Pop an item off the start of the dataset.

--------


```php
public function
Each(callable Func, mixed Args):
static
```

Run specified callable for every item in this dataset.

--------


```php
public function
EachKeyValue(callable Func, mixed Args):
static
```

Run specified callable for every item in this dataset.

--------


```php
public function
Filter(callable Func):
static
```

Modify this dataset using specified filter callable.

--------


```php
public function
FilterKeyValue(callable Func):
static
```

Modify this dataset using specified filter callable.

--------


```php
public function
Distill(callable Func):
static
```

Distill a new dataset using specified filter callable.

--------


```php
public function
DistillKeyValue(callable Func):
static
```

Distill a new dataset using specified filter callable.

--------


```php
public function
Map(callable FnVal):
static
```

Map a new dataset mapped using specified callable.

--------


```php
public function
MapKeyValue(callable FnKeyVal):
static
```

Map a new dataset mapped using specified callable.

--------


```php
public function
Remap(callable FnKey):
static
```

Remap this dataset using specified callable.

--------


```php
public function
RemapKeyValue(callable FnKeyVal):
static
```

Remap this dataset using specified callable.

--------


```php
public function
Reindex(void):
static
```

Reindex dataset into cleanly numerically indexed list.

--------


```php
public function
ReindexKeyValue(callable Func):
static
```

Reindex this dataset using the specified callable.

--------


```php
static public function
New(iterable Input):
static
```

Factory style constructor.

--------


