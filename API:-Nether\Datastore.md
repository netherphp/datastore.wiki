```
$Data->__Construct( iterable Input ): mixed;
```

No info provided.

--------

```
$Data->Import( iterable Input ): static;
```

Populate the internal dataset with the specified data.

--------

```
$Data->Load( string Filename ): static;
```

Populate the internal dataset from a file on disk (.json or .phson).

--------

```
$Data->Export( void ): array;
```

Return the internal dataset array.

--------

```
$Data->Write( string Filename ): static;
```

Write this dataset to a file on disk (.json or .phson).

--------

```
$Data->IsEmpty( void ): bool;
```

Check if the dataset has had anything put into it.

--------

```
$Data->IsList( void ): bool;
```

Check if this dataset is a "list" meaning cleanly numerically indexed.

--------

```
$Data->Count( void ): int;
```

Get how many items are in this dataset.

--------

```
$Data->Has( string|int Key ): bool;
```

Check if a key exists in the dataset.

--------

```
$Data->Get( string|int Key, mixed Default ): mixed;
```

Retrieve a key-value if it exists, otherwise return default value.

--------

```
$Data->Define( string|int Key, mixed Value ): static;
```

Set a key-value only if the key does not already exist.

--------

```
$Data->Set( string|int Key, mixed Value ): static;
```

Set a specific key-value.

--------

```
$Data->Unset( string|int Key ): static;
```

Unset a specific key-value.

--------

```
$Data->Clear( void ): static;
```

Empty the entire dataset.

--------

```
$Data->Copy( void ): static;
```

Perform a shallow copy of the dataset.

--------

```
$Data->Shuffle( void ): static;
```

Sort the dataset by its keys.

--------

```
$Data->SortByKey( ?callable Func ): static;
```

Sort the dataset by its keys.

--------

```
$Data->SortByValue( ?callable Func ): static;
```

Sort the dataset by its values.

--------

```
$Data->Push( mixed Value ): static;
```

Push a new item onto the end of the dataset.

--------

```
$Data->Pop( void ): mixed;
```

Pop an item off the end of the dataset.

--------

```
$Data->PushFirst( mixed Value ): static;
```

Push a new item onto the start of the dataset.

--------

```
$Data->PopFirst( void ): mixed;
```

Pop an item off the start of the dataset.

--------

```
$Data->Each( callable Func, mixed Args ): static;
```

Run specified callable for every item in this dataset.

--------

```
$Data->EachKeyValue( callable Func, mixed Args ): static;
```

Run specified callable for every item in this dataset.

--------

```
$Data->Filter( callable Func ): static;
```

Modify this dataset using specified filter callable.

--------

```
$Data->FilterKeyValue( callable Func ): static;
```

Modify this dataset using specified filter callable.

--------

```
$Data->Distill( callable Func ): static;
```

Distill a new dataset using specified filter callable.

--------

```
$Data->DistillKeyValue( callable Func ): static;
```

Distill a new dataset using specified filter callable.

--------

```
$Data->Map( callable FnVal ): static;
```

Map a new dataset mapped using specified callable.

--------

```
$Data->MapKeyValue( callable FnKeyVal ): static;
```

Map a new dataset mapped using specified callable.

--------

```
$Data->Remap( callable FnKey ): static;
```

Remap this dataset using specified callable.

--------

```
$Data->RemapKeyValue( callable FnKeyVal ): static;
```

Remap this dataset using specified callable.

--------

```
$Data->Reindex( void ): static;
```

Reindex dataset into cleanly numerically indexed list.

--------

```
$Data->ReindexKeyValue( callable Func ): static;
```

Reindex this dataset using the specified callable.

--------

```
Datastore::New( iterable Input ): static;
```

Factory style constructor.

--------

