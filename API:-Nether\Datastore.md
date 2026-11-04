## `AddProtectedKey`
```php
$Data->AddProtectedKey( mixed $Key, mixed $Strip ): static;
```

No info provided.


## `Blend`
```php
$Data->Blend( mixed $Input ): static;
```

Append input to end of dataset without overwriting existing keys.


## `BlendStart`
```php
$Data->BlendStart( mixed $Input ): static;
```

Prepend input to start of dataset without overwriting existing keys.


## `Clear`
```php
$Data->Clear( void ): static;
```

Empty the entire dataset.


## `ClearProtectedKeys`
```php
$Data->ClearProtectedKeys( void ): static;
```

No info provided.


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
$Data->Define( mixed $Key, mixed $Value ): static;
```

Set a key-value only if the key does not already exist.


## `Distill`
```php
$Data->Distill( mixed $Func ): static;
```

Distill a new dataset using specified filter callable.

> `Func`: `fn(mixed $Value): bool $Keep`



## `DistillKeyValue`
```php
$Data->DistillKeyValue( mixed $Func ): static;
```

Distill a new dataset using specified filter callable.

> `Func`: `fn(mixed $Key, mixed $Value): bool $Keep`



## `Each`
```php
$Data->Each( mixed $Func, mixed $Args ): static;
```

Run specified callable for every item in this dataset.

> `Func`: `fn(mixed $Value): void`



## `EachKeyValue`
```php
$Data->EachKeyValue( mixed $Func, mixed $Args ): static;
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
$Data->Filter( mixed $Func ): static;
```

Modify this dataset using specified filter callable.

> `Func`: `fn(mixed $Value): bool $Keep`



## `FilterKeyValue`
```php
$Data->FilterKeyValue( mixed $Func ): static;
```

Modify this dataset using specified filter callable.

> `Func`: `fn(mixed $Key, mixed $Value): bool $Keep`



## `Get`
```php
$Data->Get( mixed $Key, mixed $Default ): mixed;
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
$Data->Has( mixed $Key ): bool;
```

Check if a key exists in the dataset.


## `Import`
```php
$Data->Import( mixed $Input ): static;
```

Populate the internal dataset with the specified data.


## `IsEmpty`
```php
$Data->IsEmpty( void ): bool;
```

Check if the dataset has had anything put into it.


## `IsFalse`
```php
$Data->IsFalse( mixed $Key ): bool;
```

No info provided.


## `IsFalseEnough`
```php
$Data->IsFalseEnough( mixed $Key ): bool;
```

No info provided.


## `IsFirstKey`
```php
$Data->IsFirstKey( mixed $Key ): bool;
```

Check if the specified key is the first in this dataset.


## `IsLastKey`
```php
$Data->IsLastKey( mixed $Key ): bool;
```

Check if the specified key is the last in this dataset.


## `IsList`
```php
$Data->IsList( void ): bool;
```

Check if this dataset is a "list" meaning cleanly numerically indexed.


## `IsNull`
```php
$Data->IsNull( mixed $Key ): bool;
```

No info provided.


## `IsNullEnough`
```php
$Data->IsNullEnough( mixed $Key ): bool;
```

No info provided.


## `IsTrue`
```php
$Data->IsTrue( mixed $Key ): bool;
```

No info provided.


## `IsTrueEnough`
```php
$Data->IsTrueEnough( mixed $Key ): bool;
```

No info provided.


## `Join`
```php
$Data->Join( mixed $Delim ): string;
```

Join together as a string using specified delimiter.


## `Load`
```php
$Data->Load( mixed $Filename ): static;
```

Populate the internal dataset from a file on disk (.json or .phson).


## `Map`
```php
$Data->Map( mixed $Func ): static;
```

Map a new dataset mapped using specified callable.

> `Func`: `fn(mixed $Value): mixed`



## `MapKeyValue`
```php
$Data->MapKeyValue( mixed $Func ): static;
```

Map a new dataset mapped using specified callable.

> `Func`: `fn(mixed $Key, mixed $Value): mixed`



## `Merge`
```php
$Data->Merge( mixed $Input ): static;
```

Append input to end of dataset overwriting existing keys.


## `MergeStart`
```php
$Data->MergeStart( mixed $Input ): static;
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
$Data->ReindexKeyValue( mixed $Func ): static;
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
$Data->Remap( mixed $Func ): static;
```

Remap this dataset using specified callable.

> `Func`: `fn(mixed $Value): mixed`



## `RemapKeyValue`
```php
$Data->RemapKeyValue( mixed $Func ): static;
```

Remap this dataset using specified callable.

> `Func`: `fn(mixed $Key, mixed $Value): mixed`



## `RemoveProtectedKey`
```php
$Data->RemoveProtectedKey( mixed $Key ): static;
```

No info provided.


## `Roll`
```php
$Data->Roll( mixed $Func, mixed $Initial ): mixed;
```

Accumulate value by iterating over each item with the specified callable.

> `Func`: `fn(mixed $Value, mixed $Carry)`



## `RollKeyValue`
```php
$Data->RollKeyValue( mixed $Func, mixed $Initial ): mixed;
```

Accumulate value by iterating over each item with the specified callable.

> `Func`: `fn(mixed $Key, mixed $Value, mixed $Carry)`



## `Set`
```php
$Data->Set( mixed $Key, mixed $Value ): static;
```

Set a specific key-value.


## `Shuffle`
```php
$Data->Shuffle( void ): static;
```

Sort the dataset by its keys.


## `SortByKey`
```php
$Data->SortByKey( mixed $Func ): static;
```

Sort the dataset by its keys.

> `Func`: `fn(mixed $A, mixed $B): int`



## `SortByValue`
```php
$Data->SortByValue( mixed $Func ): static;
```

Sort the dataset by its values.

> `Func`: `fn(mixed $A, mixed $B): int`



## `Unset`
```php
$Data->Unset( mixed $Key ): static;
```

Unset a specific key-value.


## `Write`
```php
$Data->Write( mixed $Filename ): static;
```

Write this dataset to a file on disk (.json or .phson).


## `__Construct`
```php
new Datastore( mixed $Input ): void;
```

No info provided.


## `__DebugInfo`
```php
$Data->__DebugInfo( void ): array;
```

No info provided.


## `FromString`
```php
Datastore::FromString( mixed $Input, mixed $Delim ): static;
```

Factory to create datastore by string explosion.


## `New`
```php
Datastore::New( mixed $Input ): static;
```

Factory style constructor.


