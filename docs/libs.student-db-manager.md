[Modules](../wiki/modules) / libs/student-db-manager

# libs/student-db-manager

## References

### default

Renames and re-exports [StudentDBManager](../wiki/libs.student-db-manager#studentdbmanager)

## Classes

### StudentDBManager

#### Constructors

##### new StudentDBManager()

```ts
new StudentDBManager(
   db, 
   initCallback?, 
   errorCallback?): StudentDBManager
```

Constructs a new StudentDBManager instance.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `db` | [`DatabaseWrapper`](../wiki/utils.sqlite-wrapper#databasewrapper) | The DatabaseWrapper instance to be used for database operations. |
| `initCallback`? | () => `void` | A callback function to be called after the database table is ready. |
| `errorCallback`? | () => `void` | - |

###### Returns

[`StudentDBManager`](../wiki/libs.student-db-manager#studentdbmanager)

###### Defined in

[libs/student-db-manager.ts:17](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/student-db-manager.ts#L17)

#### Properties

| Property | Modifier | Type | Default value | Defined in |
| ------ | ------ | ------ | ------ | ------ |
| `tableName` | `readonly` | `"students"` | `"students"` | [libs/student-db-manager.ts:11](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/student-db-manager.ts#L11) |

#### Methods

##### addStudents()

```ts
addStudents(students): Promise<RunResult>
```

Adds multiple students to the database in a single operation.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `students` | [`StudentType`](../wiki/libs.student-db-manager#studenttype)[] | An array of student objects, each containing an id and name. |

###### Returns

`Promise`\<`RunResult`\>

The result of the database insertion operation.

###### Throws

An error if any of the students already exist in the database.

###### Defined in

[libs/student-db-manager.ts:44](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/student-db-manager.ts#L44)

##### getAllStudents()

```ts
getAllStudents(): Promise<StudentType[]>
```

Retrieves all students from the database.

###### Returns

`Promise`\<[`StudentType`](../wiki/libs.student-db-manager#studenttype)[]\>

A promise that resolves to an array of all student objects, each containing an id and name.

###### Defined in

[libs/student-db-manager.ts:156](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/student-db-manager.ts#L156)

##### getStudentByFuzzySearch()

```ts
getStudentByFuzzySearch(name): Promise<StudentType[]>
```

Performs a fuzzy search for students whose names match the *given pattern*.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `name` | `string` | The pattern to search for in student names. |

###### Returns

`Promise`\<[`StudentType`](../wiki/libs.student-db-manager#studenttype)[]\>

An array of students with names matching the pattern.

###### Defined in

[libs/student-db-manager.ts:143](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/student-db-manager.ts#L143)

##### getStudentByID()

```ts
getStudentByID(id): Promise<undefined | StudentType>
```

Finds a student by their ID and returns them.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | The ID of the student to find. |

###### Returns

`Promise`\<`undefined` \| [`StudentType`](../wiki/libs.student-db-manager#studenttype)\>

The student if found, otherwise undefined.

###### Defined in

[libs/student-db-manager.ts:128](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/student-db-manager.ts#L128)

##### haveStudentWithID()

```ts
haveStudentWithID(id): Promise<boolean>
```

Checks if a student exists with the given ID.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | The ID of the student to check. |

###### Returns

`Promise`\<`boolean`\>

Whether a student with the given ID exists.

###### Defined in

[libs/student-db-manager.ts:113](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/student-db-manager.ts#L113)

##### removeStudents()

```ts
removeStudents(ids): Promise<RunResult>
```

Removes a student from the database by their ID.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `ids` | `string`[] | The IDs of the students to remove. |

###### Returns

`Promise`\<`RunResult`\>

###### Defined in

[libs/student-db-manager.ts:64](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/student-db-manager.ts#L64)

##### updateStudents()

```ts
updateStudents(students): Promise<RunResult>
```

Updates the names of multiple students in a single operation.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `students` | [`StudentType`](../wiki/libs.student-db-manager#studenttype)[] | An object with student IDs as keys and the new names as values. |

###### Returns

`Promise`\<`RunResult`\>

The number of rows changed.

###### Defined in

[libs/student-db-manager.ts:89](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/student-db-manager.ts#L89)

## Type Aliases

### StudentType

```ts
type StudentType: object;
```

#### Type declaration

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `id` | `string` | [libs/student-db-manager.ts:5](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/student-db-manager.ts#L5) |
| `name` | `string` | [libs/student-db-manager.ts:6](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/student-db-manager.ts#L6) |

#### Defined in

[libs/student-db-manager.ts:4](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/student-db-manager.ts#L4)
