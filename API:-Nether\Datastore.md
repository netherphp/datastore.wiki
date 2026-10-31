## __Construct
```
new Datastore( iterable Input ): void;
```

No info provided.


## Import
```
$Data->Import( iterable Input ): static;
```

Populate the internal dataset with the specified data.


## Load
```
$Data->Load( string Filename ): static;
```

Populate the internal dataset from a file on disk (.json or .phson).


## Export
```
$Data->Export( void ): array;
```

Return the internal dataset array.


## Write
```
$Data->Write( string Filename ): static;
```

Write this dataset to a file on disk (.json or .phson).


## IsEmpty
```
$Data->IsEmpty( void ): bool;
```

Check if the dataset has had anything put into it.


## IsList
```
$Data->IsList( void ): bool;
```

Check if this dataset is a "list" meaning cleanly numerically indexed.


## Count
```
$Data->Count( void ): int;
```

Get how many items are in this dataset.


## Has
```
$Data->Has( string|int Key ): bool;
```

Check if a key exists in the dataset.


## Get
```
$Data->Get( string|int Key, mixed Default ): mixed;
```

Retrieve a key-value if it exists, otherwise return default value.


## Define
```
$Data->Define( string|int Key, mixed Value ): static;
```

Set a key-value only if the key does not already exist.


## Set
```
$Data->Set( string|int Key, mixed Value ): static;
```

Set a specific key-value.


## Unset
```
$Data->Unset( string|int Key ): static;
```

Unset a specific key-value.


## Clear
```
$Data->Clear( void ): static;
```

Empty the entire dataset.


## Copy
```
$Data->Copy( void ): static;
```

Perform a shallow copy of the dataset.


## Shuffle
```
$Data->Shuffle( void ): static;
```

Sort the dataset by its keys.


## SortByKey
```
$Data->SortByKey( ?callable Func ): static;
```

Sort the dataset by its keys.


## SortByValue
```
$Data->SortByValue( ?callable Func ): static;
```

Sort the dataset by its values.


## Push
```
$Data->Push( mixed Value ): static;
```

Push a new item onto the end of the dataset.


## Pop
```
$Data->Pop( void ): mixed;
```

Pop an item off the end of the dataset.


## PushFirst
```
$Data->PushFirst( mixed Value ): static;
```

Push a new item onto the start of the dataset.


## PopFirst
```
$Data->PopFirst( void ): mixed;
```

Pop an item off the start of the dataset.


## Each
```
$Data->Each( callable Func, mixed Args ): static;
```

Run specified callable for every item in this dataset.


## EachKeyValue
```
$Data->EachKeyValue( callable Func, mixed Args ): static;
```

Run specified callable for every item in this dataset.


## Filter
```
$Data->Filter( callable Func ): static;
```

Modify this dataset using specified filter callable.


## FilterKeyValue
```
$Data->FilterKeyValue( callable Func ): static;
```

Modify this dataset using specified filter callable.


## Distill
```
$Data->Distill( callable Func ): static;
```

Distill a new dataset using specified filter callable.


## DistillKeyValue
```
$Data->DistillKeyValue( callable Func ): static;
```

Distill a new dataset using specified filter callable.


## Map
```
$Data->Map( callable FnVal ): static;
```

Map a new dataset mapped using specified callable.


## MapKeyValue
```
$Data->MapKeyValue( callable FnKeyVal ): static;
```

Map a new dataset mapped using specified callable.


## Remap
```
$Data->Remap( callable FnKey ): static;
```

Remap this dataset using specified callable.


## RemapKeyValue
```
$Data->RemapKeyValue( callable FnKeyVal ): static;
```

Remap this dataset using specified callable.


## Reindex
```
$Data->Reindex( void ): static;
```

Reindex dataset into cleanly numerically indexed list.


## ReindexKeyValue
```
$Data->ReindexKeyValue( callable Func ): static;
```

Reindex this dataset using the specified callable.


## New
```
Datastore::New( iterable Input ): static;
```

Factory style constructor.


