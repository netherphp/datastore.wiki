## `Blend`
```php
$Data->Blend( iterable $Input ): static;
```

Append input to end of dataset without overwriting existing keys.


## `BlendStart`
```php
$Data->BlendStart( iterable $Input ): static;
```

Prepend input to start of dataset without overwriting existing keys.


## `Clear`
```php
$Data->Clear( void ): static;
```

Empty the entire dataset.


## `Copy`
```php
$Data->Copy( void ): static;
```

Perform a shallow copy of the dataset.


## `Count`
```php
$Data->Count( void ): int;
```

Get how many items are in this dataset.


## `Define`
```php
$Data->Define( string|int $Key, mixed $Value ): static;
```

Set a key-value only if the key does not already exist.


## `Distill`
```php
$Data->Distill( callable $Func ): static;
```

Distill a new dataset using specified filter callable.

> `Func`: `fn(mixed $Value): bool $Keep`



## `DistillKeyValue`
```php
$Data->DistillKeyValue( callable $Func ): static;
```

Distill a new dataset using specified filter callable.

> `Func`: `fn(mixed $Key, mixed $Value): bool $Keep`



## `Each`
```php
$Data->Each( callable $Func, mixed $Args ): static;
```

Run specified callable for every item in this dataset.

> `Func`: `fn(mixed $Value): void`



## `EachKeyValue`
```php
$Data->EachKeyValue( callable $Func, mixed $Args ): static;
```

Run specified callable for every item in this dataset.

> `Func`: `fn(mixed $Key, mixed $Value): void`



## `Export`
```php
$Data->Export( void ): array;
```

Return the internal dataset array.


## `Filter`
```php
$Data->Filter( callable $Func ): static;
```

Modify this dataset using specified filter callable.

> `Func`: `fn(mixed $Value): bool $Keep`



## `FilterKeyValue`
```php
$Data->FilterKeyValue( callable $Func ): static;
```

Modify this dataset using specified filter callable.

> `Func`: `fn(mixed $Key, mixed $Value): bool $Keep`



## `Get`
```php
$Data->Get( string|int $Key, mixed $Default ): mixed;
```

Retrieve a key-value if it exists, otherwise return default value.


## `GetFirstKey`
```php
$Data->GetFirstKey( void ): mixed;
```

Return the first key in this dataset.


## `GetFirstValue`
```php
$Data->GetFirstValue( void ): mixed;
```

Return the first value in this dataset.


## `GetKeys`
```php
$Data->GetKeys( void ): static;
```

Return a list of the keys in this dataset.


## `GetLastKey`
```php
$Data->GetLastKey( void ): mixed;
```

Return the first key in this dataset.


## `GetLastValue`
```php
$Data->GetLastValue( void ): mixed;
```

Return the last value in this dataset.


## `GetValues`
```php
$Data->GetValues( void ): static;
```

Return a list of the values in this dataset.


## `Has`
```php
$Data->Has( string|int $Key ): bool;
```

Check if a key exists in the dataset.


## `Import`
```php
$Data->Import( iterable $Input ): static;
```

Populate the internal dataset with the specified data.


## `IsEmpty`
```php
$Data->IsEmpty( void ): bool;
```

Check if the dataset has had anything put into it.


## `IsFirstKey`
```php
$Data->IsFirstKey( string|int $Key ): bool;
```

Check if the specified key is the first in this dataset.


## `IsLastKey`
```php
$Data->IsLastKey( string|int $Key ): bool;
```

Check if the specified key is the last in this dataset.


## `IsList`
```php
$Data->IsList( void ): bool;
```

Check if this dataset is a "list" meaning cleanly numerically indexed.


## `Join`
```php
$Data->Join( string $Delim ): string;
```

Join together as a string using specified delimiter.


## `Load`
```php
$Data->Load( string $Filename ): static;
```

Populate the internal dataset from a file on disk (.json or .phson).


## `Map`
```php
$Data->Map( callable $Func ): static;
```

Map a new dataset mapped using specified callable.

> `Func`: `fn(mixed $Value): mixed`



## `MapKeyValue`
```php
$Data->MapKeyValue( callable $Func ): static;
```

Map a new dataset mapped using specified callable.

> `Func`: `fn(mixed $Key, mixed $Value): mixed`



## `Merge`
```php
$Data->Merge( iterable $Input ): static;
```

Append input to end of dataset overwriting existing keys.


## `MergeStart`
```php
$Data->MergeStart( iterable $Input ): static;
```

Prepend input to start of dataset overwriting existing keys.


## `Pop`
```php
$Data->Pop( void ): mixed;
```

Pop an item off the end of the dataset.


## `PopFirst`
```php
$Data->PopFirst( void ): mixed;
```

Pop an item off the start of the dataset.


## `Push`
```php
$Data->Push( mixed $Value ): static;
```

Push a new item onto the end of the dataset.


## `PushFirst`
```php
$Data->PushFirst( mixed $Value ): static;
```

Push a new item onto the start of the dataset.


## `Reindex`
```php
$Data->Reindex( void ): static;
```

Reindex dataset into cleanly numerically indexed list.


## `ReindexKeyValue`
```php
$Data->ReindexKeyValue( callable $Func ): static;
```

Reindex this dataset using the specified callable.

> `Func`: `fn(mixed $Key, mixed $Value): NULL`

Leave key and value unchanged.
> `Func`: `fn(mixed $Key, mixed $Value): FALSE`

Remove key and data from set.
> `Func`: `fn(mixed $Key, mixed $Value): int|string`

Move existing data to specified key.
> `Func`: `fn(mixed $Key, mixed $Value): array<k,v>`

Move data to the specified key with the specified data.


## `Remap`
```php
$Data->Remap( callable $Func ): static;
```

Remap this dataset using specified callable.

> `Func`: `fn(mixed $Value): mixed`



## `RemapKeyValue`
```php
$Data->RemapKeyValue( callable $Func ): static;
```

Remap this dataset using specified callable.

> `Func`: `fn(mixed $Key, mixed $Value): mixed`



## `Set`
```php
$Data->Set( string|int $Key, mixed $Value ): static;
```

Set a specific key-value.


## `Shuffle`
```php
$Data->Shuffle( void ): static;
```

Sort the dataset by its keys.


## `SortByKey`
```php
$Data->SortByKey( ?callable $Func ): static;
```

Sort the dataset by its keys.

> `Func`: `fn(mixed $A, mixed $B): int`



## `SortByValue`
```php
$Data->SortByValue( ?callable $Func ): static;
```

Sort the dataset by its values.

> `Func`: `fn(mixed $A, mixed $B): int`



## `Unset`
```php
$Data->Unset( string|int $Key ): static;
```

Unset a specific key-value.


## `Write`
```php
$Data->Write( string $Filename ): static;
```

Write this dataset to a file on disk (.json or .phson).


## `__Construct`
```php
new Datastore( iterable $Input ): void;
```

No info provided.


## `FromString`
```php
Datastore::FromString( string $Input, string $Delim ): static;
```

Factory to create datastore by string explosion.


## `New`
```php
Datastore::New( iterable $Input ): static;
```

Factory style constructor.


