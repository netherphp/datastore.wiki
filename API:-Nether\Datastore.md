AddProtectedKey
$Data->AddProtectedKey( mixed $Key, mixed $Strip ): static;

No info provided.

Blend
$Data->Blend( mixed $Input ): static;

Append input to end of dataset without overwriting existing keys.

BlendStart
$Data->BlendStart( mixed $Input ): static;

Prepend input to start of dataset without overwriting existing keys.

Clear
$Data->Clear( void ): static;

Empty the entire dataset.

ClearProtectedKeys
$Data->ClearProtectedKeys( void ): static;

No info provided.

Copy
$Data->Copy( void ): static;

Perform a shallow copy of the dataset.

Count
$Data->Count( void ): int;

Get how many items are in this dataset.

Define
$Data->Define( mixed $Key, mixed $Value ): static;

Set a key-value only if the key does not already exist.

Distill
$Data->Distill( mixed $Func ): static;

Distill a new dataset using specified filter callable.

Func: fn(mixed $Value): bool $Keep

DistillKeyValue
$Data->DistillKeyValue( mixed $Func ): static;

Distill a new dataset using specified filter callable.

Func: fn(mixed $Key, mixed $Value): bool $Keep

Each
$Data->Each( mixed $Func, mixed $Args ): static;

Run specified callable for every item in this dataset.

Func: fn(mixed $Value): void

EachKeyValue
$Data->EachKeyValue( mixed $Func, mixed $Args ): static;

Run specified callable for every item in this dataset.

Func: fn(mixed $Key, mixed $Value): void

Export
$Data->Export( void ): array;

Return the internal dataset array.

Filter
$Data->Filter( mixed $Func ): static;

Modify this dataset using specified filter callable.

Func: fn(mixed $Value): bool $Keep

FilterKeyValue
$Data->FilterKeyValue( mixed $Func ): static;

Modify this dataset using specified filter callable.

Func: fn(mixed $Key, mixed $Value): bool $Keep

Get
$Data->Get( mixed $Key, mixed $Default ): mixed;

Retrieve a key-value if it exists, otherwise return default value.

GetFirstKey
$Data->GetFirstKey( void ): mixed;

Return the first key in this dataset.

GetFirstValue
$Data->GetFirstValue( void ): mixed;

Return the first value in this dataset.

GetKeys
$Data->GetKeys( void ): static;

Return a list of the keys in this dataset.

GetLastKey
$Data->GetLastKey( void ): mixed;

Return the first key in this dataset.

GetLastValue
$Data->GetLastValue( void ): mixed;

Return the last value in this dataset.

GetValues
$Data->GetValues( void ): static;

Return a list of the values in this dataset.

Has
$Data->Has( mixed $Key ): bool;

Check if a key exists in the dataset.

Import
$Data->Import( mixed $Input ): static;

Populate the internal dataset with the specified data.

IsEmpty
$Data->IsEmpty( void ): bool;

Check if the dataset has had anything put into it.

IsFalse
$Data->IsFalse( mixed $Key ): bool;

No info provided.

IsFalseEnough
$Data->IsFalseEnough( mixed $Key ): bool;

No info provided.

IsFirstKey
$Data->IsFirstKey( mixed $Key ): bool;

Check if the specified key is the first in this dataset.

IsLastKey
$Data->IsLastKey( mixed $Key ): bool;

Check if the specified key is the last in this dataset.

IsList
$Data->IsList( void ): bool;

Check if this dataset is a "list" meaning cleanly numerically indexed.

IsNull
$Data->IsNull( mixed $Key ): bool;

No info provided.

IsNullEnough
$Data->IsNullEnough( mixed $Key ): bool;

No info provided.

IsTrue
$Data->IsTrue( mixed $Key ): bool;

No info provided.

IsTrueEnough
$Data->IsTrueEnough( mixed $Key ): bool;

No info provided.

Join
$Data->Join( mixed $Delim ): string;

Join together as a string using specified delimiter.

Load
$Data->Load( mixed $Filename ): static;

Populate the internal dataset from a file on disk (.json or .phson).

Map
$Data->Map( mixed $Func ): static;

Map a new dataset mapped using specified callable.

Func: fn(mixed $Value): mixed

MapKeyValue
$Data->MapKeyValue( mixed $Func ): static;

Map a new dataset mapped using specified callable.

Func: fn(mixed $Key, mixed $Value): mixed

Merge
$Data->Merge( mixed $Input ): static;

Append input to end of dataset overwriting existing keys.

MergeStart
$Data->MergeStart( mixed $Input ): static;

Prepend input to start of dataset overwriting existing keys.

Pop
$Data->Pop( void ): mixed;

Pop an item off the end of the dataset.

PopFirst
$Data->PopFirst( void ): mixed;

Pop an item off the start of the dataset.

Push
$Data->Push( mixed $Value ): static;

Push a new item onto the end of the dataset.

PushFirst
$Data->PushFirst( mixed $Value ): static;

Push a new item onto the start of the dataset.

Reindex
$Data->Reindex( void ): static;

Reindex dataset into cleanly numerically indexed list.

ReindexKeyValue
$Data->ReindexKeyValue( mixed $Func ): static;

Reindex this dataset using the specified callable.

Func: fn(mixed $Key, mixed $Value): NULL

Leave key and value unchanged.

Func: fn(mixed $Key, mixed $Value): FALSE

Remove key and data from set.

Func: fn(mixed $Key, mixed $Value): int|string

Move existing data to specified key.

Func: fn(mixed $Key, mixed $Value): array<k,v>

Move data to the specified key with the specified data.

Remap
$Data->Remap( mixed $Func ): static;

Remap this dataset using specified callable.

Func: fn(mixed $Value): mixed

RemapKeyValue
$Data->RemapKeyValue( mixed $Func ): static;

Remap this dataset using specified callable.

Func: fn(mixed $Key, mixed $Value): mixed

RemoveProtectedKey
$Data->RemoveProtectedKey( mixed $Key ): static;

No info provided.

Roll
$Data->Roll( mixed $Func, mixed $Initial ): mixed;

Accumulate value by iterating over each item with the specified callable.

Func: fn(mixed $Value, mixed $Carry)

RollKeyValue
$Data->RollKeyValue( mixed $Func, mixed $Initial ): mixed;

Accumulate value by iterating over each item with the specified callable.

Func: fn(mixed $Key, mixed $Value, mixed $Carry)

Set
$Data->Set( mixed $Key, mixed $Value ): static;

Set a specific key-value.

Shuffle
$Data->Shuffle( void ): static;

Sort the dataset by its keys.

SortByKey
$Data->SortByKey( mixed $Func ): static;

Sort the dataset by its keys.

Func: fn(mixed $A, mixed $B): int

SortByValue
$Data->SortByValue( mixed $Func ): static;

Sort the dataset by its values.

Func: fn(mixed $A, mixed $B): int

Unset
$Data->Unset( mixed $Key ): static;

Unset a specific key-value.

Write
$Data->Write( mixed $Filename ): static;

Write this dataset to a file on disk (.json or .phson).

__Construct
new Datastore( mixed $Input ): void;

No info provided.

__DebugInfo
$Data->__DebugInfo( void ): array;

No info provided.

FromString
Datastore::FromString( mixed $Input, mixed $Delim ): static;

Factory to create datastore by string explosion.

New
Datastore::New( mixed $Input ): static;

Factory style constructor.