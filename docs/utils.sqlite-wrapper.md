[Modules](../wiki/modules) / utils/sqlite-wrapper

# utils/sqlite-wrapper

## References

### default

Renames and re-exports [DatabaseWrapper](../wiki/utils.sqlite-wrapper#databasewrapper)

## Classes

### DatabaseWrapper

#### Constructors

##### new DatabaseWrapper()

```ts
new DatabaseWrapper(
   dbName, 
   dbDirectory, 
   deathEvent, 
   logger): DatabaseWrapper
```

###### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `dbName` | `string` | `undefined` | The name of the database file, without extension. |
| `dbDirectory` | `string` | `"./"` | Optional: directory path where the DB file will be saved. |
| `deathEvent` | [`DeathEvent`](../wiki/utils.death-event#deathevent) | `undefined` | The death event manager |
| `logger` | [`Logger`](../wiki/utils.sqlite-wrapper#logger) | `...` | Optional: logger for debugging. |

###### Returns

[`DatabaseWrapper`](../wiki/utils.sqlite-wrapper#databasewrapper)

###### Defined in

[utils/sqlite-wrapper.ts:73](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L73)

#### Properties

| Property | Modifier | Type | Default value | Defined in |
| ------ | ------ | ------ | ------ | ------ |
| `cacheRecordMaximum` | `readonly` | `number` | `512` | [utils/sqlite-wrapper.ts:63](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L63) |
| `db` | `readonly` | `Database` | `undefined` | [utils/sqlite-wrapper.ts:59](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L59) |
| `dbPath` | `readonly` | `string` | `undefined` | [utils/sqlite-wrapper.ts:61](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L61) |
| `deathEvent` | `readonly` | [`DeathEvent`](../wiki/utils.death-event#deathevent) | `undefined` | [utils/sqlite-wrapper.ts:65](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L65) |
| `logger` | `readonly` | [`Logger`](../wiki/utils.sqlite-wrapper#logger) | `undefined` | [utils/sqlite-wrapper.ts:62](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L62) |

#### Methods

##### beginTransaction()

```ts
beginTransaction(): void
```

Begins a new transaction.

This method will throw an error if a transaction is already in progress.

###### Returns

`void`

###### Throws

If there is an error beginning the transaction.

###### Defined in

[utils/sqlite-wrapper.ts:373](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L373)

##### close()

```ts
close(): boolean
```

Closes the database.

###### Returns

`boolean`

###### Throws

If there is an error closing the database.

###### Defined in

[utils/sqlite-wrapper.ts:419](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L419)

##### commitTransaction()

```ts
commitTransaction(): void
```

Commits the current transaction.

This method will throw an error if no transaction is in progress.

###### Returns

`void`

###### Throws

If there is an error committing the transaction.

###### Defined in

[utils/sqlite-wrapper.ts:389](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L389)

##### delete()

```ts
delete(tableName, conditions): Promise<RunResult>
```

Deletes rows from the specified table where the conditions are met.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `tableName` | `string` | The name of the table to delete from. |
| `conditions` | [`WhereConditionItemType`](../wiki/utils.sqlite-wrapper#whereconditionitemtype)[] | An array of conditions to determine which rows to delete. |

###### Returns

`Promise`\<`RunResult`\>

###### Throws

If there is an error deleting the data.

###### Defined in

[utils/sqlite-wrapper.ts:349](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L349)

##### deleteTable()

```ts
deleteTable(tableName): Promise<void>
```

Deletes a table from the database.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `tableName` | `string` | The name of the table to delete. |

###### Returns

`Promise`\<`void`\>

###### Throws

If the table does not exist or if there is an error deleting the table.

###### Defined in

[utils/sqlite-wrapper.ts:151](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L151)

##### insert()

```ts
insert(
   tableName, 
   dataFrame, 
options): Promise<RunResult>
```

Inserts a new row into the table.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `tableName` | `string` | The name of the table to insert into. |
| `dataFrame` | [`TableFrameDataType`](../wiki/utils.sqlite-wrapper#tableframedatatype)[] | An object with the column names as keys and the values to insert as values. |
| `options` | `object` | - |
| `options.conflict`? | `object` | - |
| `options.conflict.action` | \| `"ROLLBACK"` \| `"FAIL"` \| `"NOTHING"` \| `"UPDATE"` \| `"IGNORE"` \| `"REPLACE"` | - |
| `options.conflict.key`? | `string` | - |

###### Returns

`Promise`\<`RunResult`\>

###### Throws

If there is an error inserting the data.

###### Defined in

[utils/sqlite-wrapper.ts:283](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L283)

##### isTableExist()

```ts
isTableExist(tableName): Promise<boolean>
```

###### Parameters

| Parameter | Type |
| ------ | ------ |
| `tableName` | `string` |

###### Returns

`Promise`\<`boolean`\>

###### Defined in

[utils/sqlite-wrapper.ts:104](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L104)

##### prepareTable()

```ts
prepareTable(tableName, frame): Promise<void>
```

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `tableName` | `string` | The name of the table. |
| `frame` | [`TableFrameInitType`](../wiki/utils.sqlite-wrapper#tableframeinittype) | An object where the keys are the column names and the values are the data types. Creates a new table with the specified columns. |

###### Returns

`Promise`\<`void`\>

###### Defined in

[utils/sqlite-wrapper.ts:120](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L120)

##### rollbackTransaction()

```ts
rollbackTransaction(): void
```

Rolls back the current transaction.

This method will throw an error if no transaction is in progress.

###### Returns

`void`

###### Throws

If there is an error rolling back the transaction.

###### Defined in

[utils/sqlite-wrapper.ts:405](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L405)

##### select()

```ts
select<T>(
   tableName, 
   columns, 
   conditions, 
   limit, 
offset): Promise<T[]>
```

Fetches data from the specified table based on the given conditions.

###### Type Parameters

| Type Parameter | Default type |
| ------ | ------ |
| `T` *extends* `QueryResult` | `QueryResult` |

###### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `tableName` | `string` | `undefined` | The name of the table to query from. |
| `columns` | `string`[] | `undefined` | The columns to fetch from the table. |
| `conditions` | [`WhereConditionItemType`](../wiki/utils.sqlite-wrapper#whereconditionitemtype)[] | `[]` | An array of conditions to filter the data by. |
| `limit` | `number` | `0` | The maximum number of rows to fetch. |
| `offset` | `number` | `0` | The number of rows to skip before fetching. |

###### Returns

`Promise`\<`T`[]\>

An array of objects representing the fetched data.

###### Throws

If there is an error fetching the filtered data.

###### Defined in

[utils/sqlite-wrapper.ts:245](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L245)

##### update()

```ts
update(
   tableName, 
   dataFrame, 
conditions): Promise<RunResult>
```

Updates rows in the specified table where the conditions are met.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `tableName` | `string` | The name of the table to update. |
| `dataFrame` | [`TableFrameDataType`](../wiki/utils.sqlite-wrapper#tableframedatatype) | An object representing the column names and the new values to update. |
| `conditions` | [`WhereConditionItemType`](../wiki/utils.sqlite-wrapper#whereconditionitemtype)[] | An array of conditions to determine which rows to update. |

###### Returns

`Promise`\<`RunResult`\>

###### Throws

If there is an error updating the data.

###### Defined in

[utils/sqlite-wrapper.ts:318](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L318)

## Type Aliases

### AvailableDataTypeType

```ts
type AvailableDataTypeType: string | number | boolean | null;
```

#### Defined in

[utils/sqlite-wrapper.ts:5](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L5)

***

### DataTypesSqlType

```ts
type DataTypesSqlType: 
  | "NULL"
  | "INTEGER"
  | "REAL"
  | "TEXT"
  | "BOOLEAN";
```

#### Defined in

[utils/sqlite-wrapper.ts:23](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L23)

***

### Logger

```ts
type Logger: object;
```

#### Type declaration

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `error` | (`message`) => `void` | [utils/sqlite-wrapper.ts:20](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L20) |
| `info` | (`message`) => `void` | [utils/sqlite-wrapper.ts:19](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L19) |

#### Defined in

[utils/sqlite-wrapper.ts:18](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L18)

***

### TableFrameDataType

```ts
type TableFrameDataType: object;
```

#### Index Signature

 \[`key`: `string`\]: `string` \| `number` \| `boolean` \| `null`

#### Defined in

[utils/sqlite-wrapper.ts:46](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L46)

***

### TableFrameInitType

```ts
type TableFrameInitType: object;
```

#### Index Signature

 \[`key`: `string`\]: `object`

#### Defined in

[utils/sqlite-wrapper.ts:26](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L26)

***

### WhereConditionItemType

```ts
type WhereConditionItemType: object;
```

#### Type declaration

| Name | Type | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `compared` | [`AvailableDataTypeType`](../wiki/utils.sqlite-wrapper#availabledatatypetype) | The compared value | [utils/sqlite-wrapper.ts:13](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L13) |
| `key` | `string` | The column name | [utils/sqlite-wrapper.ts:9](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L9) |
| `logicalOperator` | `"AND"` \| `"OR"` | The logical operator. it will be ignored if its item comes first in the expression | [utils/sqlite-wrapper.ts:15](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L15) |
| `operator` | \| `"="` \| `">"` \| `"<"` \| `">="` \| `"<="` \| `"!="` \| `"LIKE"` | The comparison operator | [utils/sqlite-wrapper.ts:11](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L11) |

#### Defined in

[utils/sqlite-wrapper.ts:7](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L7)

## Variables

### DataTypeItems

```ts
const DataTypeItems: string[];
```

#### Defined in

[utils/sqlite-wrapper.ts:24](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L24)
