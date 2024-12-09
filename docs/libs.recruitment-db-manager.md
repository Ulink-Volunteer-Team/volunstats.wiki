[Modules](../wiki/modules) / libs/recruitment-db-manager

# libs/recruitment-db-manager

## References

### default

Renames and re-exports [RecruitmentDBManager](../wiki/libs.recruitment-db-manager#recruitmentdbmanager)

## Classes

### RecruitmentDBManager

#### Constructors

##### new RecruitmentDBManager()

```ts
new RecruitmentDBManager(
   db, 
   initCallback?, 
   errorCallback?): RecruitmentDBManager
```

Constructs a new RecruitmentDBManager instance.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `db` | [`DatabaseWrapper`](../wiki/utils.sqlite-wrapper#databasewrapper) | The DatabaseWrapper instance to be used for database operations. |
| `initCallback`? | () => `void` | An optional callback function to be called after the database table is prepared. |
| `errorCallback`? | () => `void` | - |

###### Returns

[`RecruitmentDBManager`](../wiki/libs.recruitment-db-manager#recruitmentdbmanager)

###### Defined in

[libs/recruitment-db-manager.ts:23](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/recruitment-db-manager.ts#L23)

#### Properties

| Property | Modifier | Type | Default value | Defined in |
| ------ | ------ | ------ | ------ | ------ |
| `tableName` | `readonly` | `"recruitment"` | `"recruitment"` | [libs/recruitment-db-manager.ts:17](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/recruitment-db-manager.ts#L17) |

#### Methods

##### addRecruitments()

```ts
addRecruitments(recruitments): Promise<RunResult>
```

Adds new recruitments to the database.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `recruitments` | `Partial`\<[`RecruitmentDataType`](../wiki/libs.recruitment-db-manager#recruitmentdatatype)\>[] | An array of partial RecruitmentDataType objects to be inserted. The id field is automatically generated. |

###### Returns

`Promise`\<`RunResult`\>

The result of the insert command.

###### Defined in

[libs/recruitment-db-manager.ts:69](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/recruitment-db-manager.ts#L69)

##### getAllRecruitmentInfo()

```ts
getAllRecruitmentInfo(): Promise<object[]>
```

Gets all recruitment info.

###### Returns

`Promise`\<`object`[]\>

An array of objects with only the `id` and `eventName` fields.

###### Defined in

[libs/recruitment-db-manager.ts:194](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/recruitment-db-manager.ts#L194)

##### getRecruitmentByID()

```ts
getRecruitmentByID(id): Promise<undefined | RecruitmentDataType>
```

Gets a recruitment by id.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | The id of the recruitment. |

###### Returns

`Promise`\<`undefined` \| [`RecruitmentDataType`](../wiki/libs.recruitment-db-manager#recruitmentdatatype)\>

The recruitment with the given id, or undefined if it does not exist.

###### Defined in

[libs/recruitment-db-manager.ts:87](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/recruitment-db-manager.ts#L87)

##### getRecruitmentsByFuzzySearch()

```ts
getRecruitmentsByFuzzySearch(fields, search): Promise<RecruitmentDataType[]>
```

Searches for recruitments based on the given fields and search strings.
The search strings are matched using the LIKE operator with the % wildcard.
The search results are AND'd together.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `fields` | (`"department"` \| `"formFilledBy"` \| `"eventName"`)[] | The fields to search in. Allowed values are "department", "formFilledBy", and "eventName". |
| `search` | `string`[] | The search strings to match. |

###### Returns

`Promise`\<[`RecruitmentDataType`](../wiki/libs.recruitment-db-manager#recruitmentdatatype)[]\>

An array of RecruitmentDataType objects that match the search criteria.

###### Defined in

[libs/recruitment-db-manager.ts:153](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/recruitment-db-manager.ts#L153)

##### haveRecruitmentWithID()

```ts
haveRecruitmentWithID(id): Promise<boolean>
```

Checks if a recruitment with the given id exists in the database.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | The id to check |

###### Returns

`Promise`\<`boolean`\>

Whether a recruitment with the given id exists

###### Defined in

[libs/recruitment-db-manager.ts:102](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/recruitment-db-manager.ts#L102)

##### removeRecruitments()

```ts
removeRecruitments(ids): Promise<RunResult>
```

Deletes recruitments from the database by their IDs.

**THE DATA RELATED IN THE EVENT TABLE SHOULD BE DELETED IN ADVANCE!**

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `ids` | `string`[] | The IDs of the recruitments to delete. |

###### Returns

`Promise`\<`RunResult`\>

The result of the delete command.

###### Throws

If any recruitment with the given id does not exist.

###### Defined in

[libs/recruitment-db-manager.ts:170](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/recruitment-db-manager.ts#L170)

##### updateRecruitments()

```ts
updateRecruitments(records): Promise<RunResult>
```

Updates the recruitment data for multiple records.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `records` | `Partial`\<[`RecruitmentDataType`](../wiki/libs.recruitment-db-manager#recruitmentdatatype)\>[] | An array of partial RecruitmentDataType objects containing the fields to update. |

###### Returns

`Promise`\<`RunResult`\>

A single RunResult object representing the result of the update command.

###### Throws

If any of the recruitments with the given id do not exist.

###### Defined in

[libs/recruitment-db-manager.ts:118](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/recruitment-db-manager.ts#L118)

## Type Aliases

### RecruitmentDataType

```ts
type RecruitmentDataType: object;
```

#### Type declaration

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `additionalNotes` | `string` | [libs/recruitment-db-manager.ts:12](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/recruitment-db-manager.ts#L12) |
| `department` | `string` | [libs/recruitment-db-manager.ts:7](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/recruitment-db-manager.ts#L7) |
| `eventName` | `string` | [libs/recruitment-db-manager.ts:9](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/recruitment-db-manager.ts#L9) |
| `eventTime` | `number` | [libs/recruitment-db-manager.ts:10](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/recruitment-db-manager.ts#L10) |
| `formFilledBy` | `string` | [libs/recruitment-db-manager.ts:8](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/recruitment-db-manager.ts#L8) |
| `id` | `string` | [libs/recruitment-db-manager.ts:6](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/recruitment-db-manager.ts#L6) |
| `volunteerHours` | `number` | [libs/recruitment-db-manager.ts:11](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/recruitment-db-manager.ts#L11) |

#### Defined in

[libs/recruitment-db-manager.ts:5](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/recruitment-db-manager.ts#L5)
