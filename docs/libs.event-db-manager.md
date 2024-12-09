[Modules](../wiki/modules) / libs/event-db-manager

# libs/event-db-manager

## References

### default

Renames and re-exports [EventDBManager](../wiki/libs.event-db-manager#eventdbmanager)

## Classes

### EventDBManager

#### Constructors

##### new EventDBManager()

```ts
new EventDBManager(
   db, 
   studentDB, 
   recruitmentDB, 
   initCallback?): EventDBManager
```

Constructs a new EventDBManager instance.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `db` | [`DatabaseWrapper`](../wiki/utils.sqlite-wrapper#databasewrapper) | The DatabaseWrapper instance to be used for database operations. |
| `studentDB` | [`StudentDBManager`](../wiki/libs.student-db-manager#studentdbmanager) | The StudentDBManager instance to be used for student database operations. |
| `recruitmentDB` | [`RecruitmentDBManager`](../wiki/libs.recruitment-db-manager#recruitmentdbmanager) | The RecruitmentDBManager instance to be used for recruitment database operations. |
| `initCallback`? | () => `void` | - |

###### Returns

[`EventDBManager`](../wiki/libs.event-db-manager#eventdbmanager)

###### Defined in

[libs/event-db-manager.ts:19](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/event-db-manager.ts#L19)

#### Properties

| Property | Modifier | Type | Default value | Defined in |
| ------ | ------ | ------ | ------ | ------ |
| `db` | `public` | [`DatabaseWrapper`](../wiki/utils.sqlite-wrapper#databasewrapper) | `undefined` | [libs/event-db-manager.ts:9](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/event-db-manager.ts#L9) |
| `recruitmentDB` | `public` | [`RecruitmentDBManager`](../wiki/libs.recruitment-db-manager#recruitmentdbmanager) | `undefined` | [libs/event-db-manager.ts:11](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/event-db-manager.ts#L11) |
| `studentDB` | `public` | [`StudentDBManager`](../wiki/libs.student-db-manager#studentdbmanager) | `undefined` | [libs/event-db-manager.ts:10](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/event-db-manager.ts#L10) |
| `tableName` | `readonly` | `"event"` | `"event"` | [libs/event-db-manager.ts:12](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/event-db-manager.ts#L12) |

#### Methods

##### addRecords()

```ts
addRecords(records): Promise<object>
```

Adds multiple event records associating students with events to the database.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `records` | `object`[] | An array of objects, each containing a studentID and an eventID representing the association to be added. |

###### Returns

`Promise`\<`object`\>

A promise that resolves to an object containing the number of changes
         made and the ID of the last inserted row.

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `changes` | `number` | [libs/event-db-manager.ts:71](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/event-db-manager.ts#L71) |
| `lastInsertRowid` | `number` \| `bigint` | [libs/event-db-manager.ts:72](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/event-db-manager.ts#L72) |

###### Throws

An error if any of the student or event IDs do not exist in their
        respective databases.

###### Defined in

[libs/event-db-manager.ts:58](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/event-db-manager.ts#L58)

##### calculateVolunteerHour()

```ts
calculateVolunteerHour(studentID, beginTime): Promise<number>
```

Calculates the total volunteer hours for a given student starting from a specific time.

###### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `studentID` | `string` | `undefined` | The ID of the student whose volunteer hours are to be calculated. |
| `beginTime` | `number` | `0` | The starting time (in milliseconds) from which to calculate the volunteer hours. Defaults to 0. |

###### Returns

`Promise`\<`number`\>

A promise that resolves to the total number of volunteer hours.

###### Defined in

[libs/event-db-manager.ts:157](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/event-db-manager.ts#L157)

##### deleteRecords()

```ts
deleteRecords(records): Promise<object>
```

Deletes records from the Event table for the given student and event ID pairs.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `records` | `object`[] | An array of objects each containing a studentID and an eventID representing the records to be deleted. |

###### Returns

`Promise`\<`object`\>

A promise that resolves to a RunResult object representing the result of the deletion
operation, or rejects with a warning message if any student or event does not exist.

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `changes` | `number` | [libs/event-db-manager.ts:241](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/event-db-manager.ts#L241) |
| `lastInsertRowid` | `number` \| `bigint` | [libs/event-db-manager.ts:242](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/event-db-manager.ts#L242) |

###### Throws

An error if any student or event associated with the given IDs does not exist in the database.

###### Defined in

[libs/event-db-manager.ts:215](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/event-db-manager.ts#L215)

##### deleteRecordsByEventID()

```ts
deleteRecordsByEventID(eventID): Promise<RunResult>
```

Deletes all records associated with the given event ID.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `eventID` | `string` | The ID of the event whose records are to be deleted. |

###### Returns

`Promise`\<`RunResult`\>

A promise that resolves to a RunResult object representing the result of the deletion operation.

###### Throws

An error if the event does not exist in the database.

###### Defined in

[libs/event-db-manager.ts:195](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/event-db-manager.ts#L195)

##### deleteRecordsByStudentID()

```ts
deleteRecordsByStudentID(studentID): Promise<RunResult>
```

Deletes all records associated with the given student ID.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `studentID` | `string` | The ID of the student whose records are to be deleted. |

###### Returns

`Promise`\<`RunResult`\>

A promise that resolves to a RunResult object representing the result of the deletion operation.

###### Throws

An error if the student does not exist in the database.

###### Defined in

[libs/event-db-manager.ts:177](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/event-db-manager.ts#L177)

##### getRecruitmentIDsByStudentID()

```ts
getRecruitmentIDsByStudentID(studentID): Promise<string[]>
```

Retrieves a list of event IDs of events that the given student is volunteering for.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `studentID` | `string` | The ID of the student. |

###### Returns

`Promise`\<`string`[]\>

A promise that resolves to an array of event IDs.

###### Throws

An error if the student does not exist in the database.

###### Defined in

[libs/event-db-manager.ts:141](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/event-db-manager.ts#L141)

##### getStudentIDsByRecruitmentID()

```ts
getStudentIDsByRecruitmentID(eventID): Promise<string[]>
```

Retrieves a list of student IDs of students volunteering for the given event.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `eventID` | `string` | The ID of the event. |

###### Returns

`Promise`\<`string`[]\>

A promise that resolves to an array of student IDs.

###### Throws

An error if the event does not exist in the database.

###### Defined in

[libs/event-db-manager.ts:125](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/event-db-manager.ts#L125)

##### updateEventsOfAStudent()

```ts
updateEventsOfAStudent(studentID, eventIDs): Promise<void>
```

Updates the events associated with a specific student by adding new events and removing old ones.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `studentID` | `string` | The ID of the student whose events are being updated. |
| `eventIDs` | `string`[] | An array of event IDs that the student should be associated with. |

###### Returns

`Promise`\<`void`\>

###### Throws

An error if updating the events fails.

###### Defined in

[libs/event-db-manager.ts:83](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/event-db-manager.ts#L83)

##### updateStudentsOfAnEvent()

```ts
updateStudentsOfAnEvent(eventID, studentIDs): Promise<void>
```

Updates the students associated with a specific event by adding new students and removing old ones.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `eventID` | `string` | The ID of the event whose students are being updated. |
| `studentIDs` | `string`[] | An array of student IDs that the event should be associated with. |

###### Returns

`Promise`\<`void`\>

###### Throws

An error if updating the students fails.

###### Defined in

[libs/event-db-manager.ts:104](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/event-db-manager.ts#L104)
