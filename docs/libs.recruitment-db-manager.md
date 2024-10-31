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
new RecruitmentDBManager(db, initCallback?): RecruitmentDBManager
```

Constructs a new RecruitmentDBManager instance.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `db` | [`DatabaseWrapper`](../wiki/utils.sqlite-wrapper#databasewrapper) | The DatabaseWrapper instance to be used for database operations. |
| `initCallback`? | () => `void` | An optional callback function to be called after the database table is prepared. |

###### Returns

[`RecruitmentDBManager`](../wiki/libs.recruitment-db-manager#recruitmentdbmanager)

###### Defined in

[src/libs/recruitment-db-manager.ts:22](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/recruitment-db-manager.ts#L22)

#### Properties

| Property | Modifier | Type | Default value | Defined in |
| ------ | ------ | ------ | ------ | ------ |
| `tableName` | `readonly` | `"recruitment"` | `"recruitment"` | [src/libs/recruitment-db-manager.ts:16](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/recruitment-db-manager.ts#L16) |

#### Methods

##### addRecruitment()

```ts
addRecruitment(recruitment): Promise<RunResult>
```

Adds a new recruitment to the database.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `recruitment` | `Partial`\<[`RecruitmentDataType`](../wiki/libs.recruitment-db-manager#recruitmentdatatype)\> | A partial RecruitmentDataType object to be inserted. The id field is automatically generated. |

###### Returns

`Promise`\<`RunResult`\>

The result of the insert command.

###### Defined in

[src/libs/recruitment-db-manager.ts:63](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/recruitment-db-manager.ts#L63)

##### fuzzySearch()

```ts
fuzzySearch(fields, search): Promise<RecruitmentDataType[]>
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

[src/libs/recruitment-db-manager.ts:134](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/recruitment-db-manager.ts#L134)

##### getRecruitment()

```ts
getRecruitment(id): Promise<RecruitmentDataType>
```

Gets a recruitment by id.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | The id of the recruitment. |

###### Returns

`Promise`\<[`RecruitmentDataType`](../wiki/libs.recruitment-db-manager#recruitmentdatatype)\>

The recruitment with the given id, or undefined if it does not exist.

###### Defined in

[src/libs/recruitment-db-manager.ts:81](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/recruitment-db-manager.ts#L81)

##### haveRecruitment()

```ts
haveRecruitment(id): Promise<boolean>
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

[src/libs/recruitment-db-manager.ts:95](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/recruitment-db-manager.ts#L95)

##### removeRecruitment()

```ts
removeRecruitment(id): Promise<RunResult>
```

Deletes a recruitment from the database.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | The id of the recruitment to delete. |

###### Returns

`Promise`\<`RunResult`\>

The result of the delete command.

###### Throws

If the recruitment with the given id does not exist.

###### Defined in

[src/libs/recruitment-db-manager.ts:149](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/recruitment-db-manager.ts#L149)

##### updateRecruitment()

```ts
updateRecruitment(id, recruitment): Promise<RunResult>
```

Updates the recruitment data for a given id.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | The id of the recruitment to update. |
| `recruitment` | `Partial`\<[`RecruitmentDataType`](../wiki/libs.recruitment-db-manager#recruitmentdatatype)\> | A partial RecruitmentDataType object containing the fields to update. |

###### Returns

`Promise`\<`RunResult`\>

The result of the update command.

###### Throws

If the recruitment with the given id does not exist.

###### Defined in

[src/libs/recruitment-db-manager.ts:112](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/recruitment-db-manager.ts#L112)

## Type Aliases

### RecruitmentDataType

```ts
type RecruitmentDataType: object;
```

#### Type declaration

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `additionalNotes` | `string` | [src/libs/recruitment-db-manager.ts:11](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/recruitment-db-manager.ts#L11) |
| `department` | `string` | [src/libs/recruitment-db-manager.ts:6](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/recruitment-db-manager.ts#L6) |
| `eventName` | `string` | [src/libs/recruitment-db-manager.ts:8](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/recruitment-db-manager.ts#L8) |
| `eventTime` | `number` | [src/libs/recruitment-db-manager.ts:9](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/recruitment-db-manager.ts#L9) |
| `formFilledBy` | `string` | [src/libs/recruitment-db-manager.ts:7](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/recruitment-db-manager.ts#L7) |
| `id` | `string` | [src/libs/recruitment-db-manager.ts:5](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/recruitment-db-manager.ts#L5) |
| `volunteerHours` | `number` | [src/libs/recruitment-db-manager.ts:10](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/recruitment-db-manager.ts#L10) |

#### Defined in

[src/libs/recruitment-db-manager.ts:4](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/recruitment-db-manager.ts#L4)
