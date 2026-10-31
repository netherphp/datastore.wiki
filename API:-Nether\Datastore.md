> ->**`__Construct`(** *`iterable Input`* **):** *`mixed`*;

No info provided.

--------

> ->**`Import`(** *`iterable Input`* **):** *`static`*;

Populate the internal dataset with the specified data.

--------

> ->**`Load`(** *`string Filename`* **):** *`static`*;

Populate the internal dataset from a file on disk (.json or .phson).

--------

> ->**`Export`(** *`void`* **):** *`array`*;

Return the internal dataset array.

--------

> ->**`Write`(** *`string Filename`* **):** *`static`*;

Write this dataset to a file on disk (.json or .phson).

--------

> ->**`IsEmpty`(** *`void`* **):** *`bool`*;

Check if the dataset has had anything put into it.

--------

> ->**`IsList`(** *`void`* **):** *`bool`*;

Check if this dataset is a "list" meaning cleanly numerically indexed.

--------

> ->**`Count`(** *`void`* **):** *`int`*;

Get how many items are in this dataset.

--------

> ->**`Has`(** *`string|int Key`* **):** *`bool`*;

Check if a key exists in the dataset.

--------

> ->**`Get`(** *`string|int Key, mixed Default`* **):** *`mixed`*;

Retrieve a key-value if it exists, otherwise return default value.

--------

> ->**`Define`(** *`string|int Key, mixed Value`* **):** *`static`*;

Set a key-value only if the key does not already exist.

--------

> ->**`Set`(** *`string|int Key, mixed Value`* **):** *`static`*;

Set a specific key-value.

--------

> ->**`Unset`(** *`string|int Key`* **):** *`static`*;

Unset a specific key-value.

--------

> ->**`Clear`(** *`void`* **):** *`static`*;

Empty the entire dataset.

--------

> ->**`Copy`(** *`void`* **):** *`static`*;

Perform a shallow copy of the dataset.

--------

> ->**`Shuffle`(** *`void`* **):** *`static`*;

Sort the dataset by its keys.

--------

> ->**`SortByKey`(** *`?callable Func`* **):** *`static`*;

Sort the dataset by its keys.

--------

> ->**`SortByValue`(** *`?callable Func`* **):** *`static`*;

Sort the dataset by its values.

--------

> ->**`Push`(** *`mixed Value`* **):** *`static`*;

Push a new item onto the end of the dataset.

--------

> ->**`Pop`(** *`void`* **):** *`mixed`*;

Pop an item off the end of the dataset.

--------

> ->**`PushFirst`(** *`mixed Value`* **):** *`static`*;

Push a new item onto the start of the dataset.

--------

> ->**`PopFirst`(** *`void`* **):** *`mixed`*;

Pop an item off the start of the dataset.

--------

> ->**`Each`(** *`callable Func, mixed Args`* **):** *`static`*;

Run specified callable for every item in this dataset.

--------

> ->**`EachKeyValue`(** *`callable Func, mixed Args`* **):** *`static`*;

Run specified callable for every item in this dataset.

--------

> ->**`Filter`(** *`callable Func`* **):** *`static`*;

Modify this dataset using specified filter callable.

--------

> ->**`FilterKeyValue`(** *`callable Func`* **):** *`static`*;

Modify this dataset using specified filter callable.

--------

> ->**`Distill`(** *`callable Func`* **):** *`static`*;

Distill a new dataset using specified filter callable.

--------

> ->**`DistillKeyValue`(** *`callable Func`* **):** *`static`*;

Distill a new dataset using specified filter callable.

--------

> ->**`Map`(** *`callable FnVal`* **):** *`static`*;

Map a new dataset mapped using specified callable.

--------

> ->**`MapKeyValue`(** *`callable FnKeyVal`* **):** *`static`*;

Map a new dataset mapped using specified callable.

--------

> ->**`Remap`(** *`callable FnKey`* **):** *`static`*;

Remap this dataset using specified callable.

--------

> ->**`RemapKeyValue`(** *`callable FnKeyVal`* **):** *`static`*;

Remap this dataset using specified callable.

--------

> ->**`Reindex`(** *`void`* **):** *`static`*;

Reindex dataset into cleanly numerically indexed list.

--------

> ->**`ReindexKeyValue`(** *`callable Func`* **):** *`static`*;

Reindex this dataset using the specified callable.

--------

> ::**`New`(** *`iterable Input`* **):** *`static`*;

Factory style constructor.

--------

