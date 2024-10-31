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

[src/utils/sqlite-wrapper.ts:71](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L71)

#### Properties

| Property | Modifier | Type | Default value | Defined in |
| ------ | ------ | ------ | ------ | ------ |
| `cacheRecordMaximum` | `readonly` | `number` | `512` | [src/utils/sqlite-wrapper.ts:61](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L61) |
| `db` | `readonly` | `Database` | `undefined` | [src/utils/sqlite-wrapper.ts:57](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L57) |
| `dbPath` | `readonly` | `string` | `undefined` | [src/utils/sqlite-wrapper.ts:59](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L59) |
| `deathEvent` | `readonly` | [`DeathEvent`](../wiki/utils.death-event#deathevent) | `undefined` | [src/utils/sqlite-wrapper.ts:63](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L63) |
| `logger` | `readonly` | [`Logger`](../wiki/utils.sqlite-wrapper#logger) | `undefined` | [src/utils/sqlite-wrapper.ts:60](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L60) |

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

[src/utils/sqlite-wrapper.ts:356](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L356)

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

[src/utils/sqlite-wrapper.ts:402](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L402)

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

[src/utils/sqlite-wrapper.ts:372](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L372)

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

[src/utils/sqlite-wrapper.ts:332](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L332)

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

[src/utils/sqlite-wrapper.ts:138](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L138)

##### insert()

```ts
insert(tableName, dataFrame): Promise<RunResult>
```

Inserts a new row into the table.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `tableName` | `string` | The name of the table to insert into. |
| `dataFrame` | [`TableFrameDataType`](../wiki/utils.sqlite-wrapper#tableframedatatype)[] | An object with the column names as keys and the values to insert as values. |

###### Returns

`Promise`\<`RunResult`\>

###### Throws

If there is an error inserting the data.

###### Defined in

[src/utils/sqlite-wrapper.ts:270](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L270)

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

[src/utils/sqlite-wrapper.ts:107](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L107)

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

[src/utils/sqlite-wrapper.ts:388](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L388)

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

[src/utils/sqlite-wrapper.ts:232](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L232)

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

[src/utils/sqlite-wrapper.ts:301](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L301)

## Type Aliases

### AvailableDataTypeType

```ts
type AvailableDataTypeType: string | number | boolean | null;
```

#### Defined in

[src/utils/sqlite-wrapper.ts:4](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L4)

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

[src/utils/sqlite-wrapper.ts:22](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L22)

***

### Logger

```ts
type Logger: object;
```

#### Type declaration

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `error` | (`message`) => `void` | [src/utils/sqlite-wrapper.ts:19](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L19) |
| `info` | (`message`) => `void` | [src/utils/sqlite-wrapper.ts:18](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L18) |

#### Defined in

[src/utils/sqlite-wrapper.ts:17](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L17)

***

### TableFrameDataType

```ts
type TableFrameDataType: object;
```

#### Index Signature

 \[`key`: `string`\]: `string` \| `number` \| `boolean` \| `null`

#### Defined in

[src/utils/sqlite-wrapper.ts:45](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L45)

***

### TableFrameInitType

```ts
type TableFrameInitType: object;
```

#### Index Signature

 \[`key`: `string`\]: `object`

#### Defined in

[src/utils/sqlite-wrapper.ts:25](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L25)

***

### WhereConditionItemType

```ts
type WhereConditionItemType: object;
```

#### Type declaration

| Name | Type | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `compared` | [`AvailableDataTypeType`](../wiki/utils.sqlite-wrapper#availabledatatypetype) | The compared value | [src/utils/sqlite-wrapper.ts:12](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L12) |
| `key` | `string` | The column name | [src/utils/sqlite-wrapper.ts:8](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L8) |
| `logicalOperator` | `"AND"` \| `"OR"` | The logical operator. it will be ignored if its item comes first in the expression | [src/utils/sqlite-wrapper.ts:14](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L14) |
| `operator` | \| `"="` \| `">"` \| `"<"` \| `">="` \| `"<="` \| `"!="` \| `"LIKE"` | The comparison operator | [src/utils/sqlite-wrapper.ts:10](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L10) |

#### Defined in

[src/utils/sqlite-wrapper.ts:6](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L6)

## Variables

### DataTypeItems

```ts
const DataTypeItems: string[];
```

#### Defined in

[src/utils/sqlite-wrapper.ts:23](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L23)
