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

[utils/sqlite-wrapper.ts:76](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L76)

#### Properties

| Property | Modifier | Type | Default value | Defined in |
| ------ | ------ | ------ | ------ | ------ |
| `cacheRecordMaximum` | `readonly` | `number` | `512` | [utils/sqlite-wrapper.ts:66](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L66) |
| `db` | `readonly` | `Database` | `undefined` | [utils/sqlite-wrapper.ts:62](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L62) |
| `dbPath` | `readonly` | `string` | `undefined` | [utils/sqlite-wrapper.ts:64](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L64) |
| `deathEvent` | `readonly` | [`DeathEvent`](../wiki/utils.death-event#deathevent) | `undefined` | [utils/sqlite-wrapper.ts:68](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L68) |
| `logger` | `readonly` | [`Logger`](../wiki/utils.sqlite-wrapper#logger) | `undefined` | [utils/sqlite-wrapper.ts:65](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L65) |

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

[utils/sqlite-wrapper.ts:377](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L377)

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

[utils/sqlite-wrapper.ts:423](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L423)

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

[utils/sqlite-wrapper.ts:393](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L393)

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

[utils/sqlite-wrapper.ts:353](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L353)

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

[utils/sqlite-wrapper.ts:154](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L154)

##### exportToExcel()

```ts
exportToExcel(
   path, 
   formatter, 
sheetsOptionsProvider): Promise<void>
```

Exports the contents of all tables in this database to an Excel file (.xlsx).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `path` | `string` | The path to write the Excel file to. |
| `formatter` | (`table`, `key`, `value`) => `unknown` | An optional function to format each value before writing it to the Excel file. The function takes three parameters: the name of the table, the key of the value, and the value itself. It should return the formatted value. The default formatter simply returns the value. |
| `sheetsOptionsProvider` | (`table`) => `WorkSheetOptions` | An optional function to provide options for each worksheet. The function takes the name of the table as a parameter and should return the `WorkSheetOptions` object. |

###### Returns

`Promise`\<`void`\>

A promise that resolves when the Excel file has been written.

###### Defined in

[utils/sqlite-wrapper.ts:449](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L449)

##### importFromExcel()

```ts
importFromExcel(path, formatter): Promise<void>
```

Imports data from an Excel file (.xlsx) into this database.

The data type is guessed from the excel file. If the data type is not recognized, it will be imported as a string.

If the table does not exist, it will be created.

If the table does exist, the guessed schema of data in the excel file must be the same as the schema of the table in the database,
otherwise the sheet will be ignored.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `path` | `string` | The path to the Excel file. |
| `formatter` | (`table`, `key`, `value`) => `unknown` | An optional function to format each value before inserting it into the database. The function takes three parameters: the name of the table, the key of the value, and the value itself. It should return the formatted value. The default formatter simply returns the value. |

###### Returns

`Promise`\<`void`\>

###### Throws

If there is an error importing the Excel file or inserting the data into the database.

---

**NOTE**: To convert the timestamp in Excel to Unix timestamp in milliseconds, use the formatter and the following code:

```javascript
const UnixTimestamp = Math.floor((ExcelTimestamp - 25569) * 86400000);
```

###### Defined in

[utils/sqlite-wrapper.ts:501](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L501)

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
| `options.conflict.action` | \| `"ROLLBACK"` \| `"FAIL"` \| `"NOTHING"` \| `"UPDATE"` \| `"REPLACE"` | - |
| `options.conflict.columns` | `string`[] | - |

###### Returns

`Promise`\<`RunResult`\>

###### Throws

If there is an error inserting the data.

###### Defined in

[utils/sqlite-wrapper.ts:286](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L286)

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

[utils/sqlite-wrapper.ts:107](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L107)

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

[utils/sqlite-wrapper.ts:123](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L123)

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

[utils/sqlite-wrapper.ts:409](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L409)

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

[utils/sqlite-wrapper.ts:248](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L248)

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

[utils/sqlite-wrapper.ts:322](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L322)

## Type Aliases

### AvailableDataTypeType

```ts
type AvailableDataTypeType: string | number | boolean | null;
```

#### Defined in

[utils/sqlite-wrapper.ts:7](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L7)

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

[utils/sqlite-wrapper.ts:26](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L26)

***

### Logger

```ts
type Logger: object;
```

#### Type declaration

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `error` | (`message`) => `void` | [utils/sqlite-wrapper.ts:23](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L23) |
| `info` | (`message`) => `void` | [utils/sqlite-wrapper.ts:21](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L21) |
| `warn` | (`message`) => `void` | [utils/sqlite-wrapper.ts:22](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L22) |

#### Defined in

[utils/sqlite-wrapper.ts:20](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L20)

***

### TableFrameDataType

```ts
type TableFrameDataType: object;
```

#### Index Signature

 \[`key`: `string`\]: `string` \| `number` \| `boolean` \| `null`

#### Defined in

[utils/sqlite-wrapper.ts:49](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L49)

***

### TableFrameInitType

```ts
type TableFrameInitType: object;
```

#### Index Signature

 \[`key`: `string`\]: `object`

#### Defined in

[utils/sqlite-wrapper.ts:29](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L29)

***

### WhereConditionItemType

```ts
type WhereConditionItemType: object;
```

#### Type declaration

| Name | Type | Description | Defined in |
| ------ | ------ | ------ | ------ |
| `compared` | [`AvailableDataTypeType`](../wiki/utils.sqlite-wrapper#availabledatatypetype) | The compared value | [utils/sqlite-wrapper.ts:15](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L15) |
| `key` | `string` | The column name | [utils/sqlite-wrapper.ts:11](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L11) |
| `logicalOperator` | `"AND"` \| `"OR"` | The logical operator. it will be ignored if its item comes first in the expression | [utils/sqlite-wrapper.ts:17](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L17) |
| `operator` | \| `"="` \| `">"` \| `"<"` \| `">="` \| `"<="` \| `"!="` \| `"LIKE"` | The comparison operator | [utils/sqlite-wrapper.ts:13](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L13) |

#### Defined in

[utils/sqlite-wrapper.ts:9](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L9)

## Variables

### DataTypeItems

```ts
const DataTypeItems: string[];
```

#### Defined in

[utils/sqlite-wrapper.ts:27](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/sqlite-wrapper.ts#L27)
