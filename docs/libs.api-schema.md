[Modules](../wiki/modules) / libs/api-schema

# libs/api-schema

## Variables

### api\_addRecruitmentSchema

```ts
const api_addRecruitmentSchema: ZodObject<object, "strip", ZodTypeAny, object, object>;
```

#### Type declaration

| Name | Type | Default value | Defined in |
| ------ | ------ | ------ | ------ |
| `recruitment` | `ZodObject`\<`object`, `"strip"`, `ZodTypeAny`, `object`, `object`\> | data\_recruitmentSchema | [src/libs/api-schema.ts:83](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L83) |
| `token` | `ZodString` | - | [src/libs/api-schema.ts:82](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L82) |

#### Defined in

[src/libs/api-schema.ts:81](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L81)

***

### api\_addStudentBulkSchema

```ts
const api_addStudentBulkSchema: ZodObject<object, "strip", ZodTypeAny, object, object>;
```

#### Type declaration

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `students` | `ZodArray`\<`ZodObject`\<`object`, `"strip"`, `ZodTypeAny`, `object`, `object`\>, `"many"`\> | [src/libs/api-schema.ts:63](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L63) |
| `token` | `ZodString` | [src/libs/api-schema.ts:62](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L62) |

#### Defined in

[src/libs/api-schema.ts:61](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L61)

***

### api\_addStudentSchema

```ts
const api_addStudentSchema: ZodObject<object, "strip", ZodTypeAny, object, object>;
```

#### Type declaration

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `student` | `ZodObject`\<`object`, `"strip"`, `ZodTypeAny`, `object`, `object`\> | [src/libs/api-schema.ts:55](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L55) |
| `token` | `ZodString` | [src/libs/api-schema.ts:54](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L54) |

#### Defined in

[src/libs/api-schema.ts:53](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L53)

***

### api\_addVolunteerToEventBulkSchema

```ts
const api_addVolunteerToEventBulkSchema: ZodObject<object, "strip", ZodTypeAny, object, object>;
```

#### Type declaration

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `eventID` | `ZodString` | [src/libs/api-schema.ts:110](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L110) |
| `studentIDs` | `ZodArray`\<`ZodString`, `"many"`\> | [src/libs/api-schema.ts:111](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L111) |
| `token` | `ZodString` | [src/libs/api-schema.ts:109](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L109) |

#### Defined in

[src/libs/api-schema.ts:108](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L108)

***

### api\_addVolunteerToEventSchema

```ts
const api_addVolunteerToEventSchema: ZodObject<object, "strip", ZodTypeAny, object, object>;
```

#### Type declaration

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `eventID` | `ZodString` | [src/libs/api-schema.ts:104](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L104) |
| `studentID` | `ZodString` | [src/libs/api-schema.ts:105](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L105) |
| `token` | `ZodString` | [src/libs/api-schema.ts:103](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L103) |

#### Defined in

[src/libs/api-schema.ts:102](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L102)

***

### api\_deleteRecruitmentSchema

```ts
const api_deleteRecruitmentSchema: ZodObject<object, "strip", ZodTypeAny, object, object>;
```

#### Type declaration

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `id` | `ZodString` | [src/libs/api-schema.ts:99](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L99) |
| `token` | `ZodString` | [src/libs/api-schema.ts:98](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L98) |

#### Defined in

[src/libs/api-schema.ts:97](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L97)

***

### api\_deleteStudentSchema

```ts
const api_deleteStudentSchema: ZodObject<object, "strip", ZodTypeAny, object, object>;
```

#### Type declaration

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `id` | `ZodString` | [src/libs/api-schema.ts:77](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L77) |
| `token` | `ZodString` | [src/libs/api-schema.ts:78](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L78) |

#### Defined in

[src/libs/api-schema.ts:76](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L76)

***

### api\_fuzzySearchStudentSchema

```ts
const api_fuzzySearchStudentSchema: ZodObject<object, "strip", ZodTypeAny, object, object>;
```

#### Type declaration

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `queryName` | `ZodString` | [src/libs/api-schema.ts:73](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L73) |
| `token` | `ZodString` | [src/libs/api-schema.ts:72](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L72) |

#### Defined in

[src/libs/api-schema.ts:71](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L71)

***

### api\_getEventsFromVolunteerSchema

```ts
const api_getEventsFromVolunteerSchema: ZodObject<object, "strip", ZodTypeAny, object, object>;
```

#### Type declaration

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `limit` | `ZodNumber` | [src/libs/api-schema.ts:124](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L124) |
| `offset` | `ZodNumber` | [src/libs/api-schema.ts:125](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L125) |
| `studentID` | `ZodString` | [src/libs/api-schema.ts:123](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L123) |
| `token` | `ZodString` | [src/libs/api-schema.ts:122](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L122) |

#### Defined in

[src/libs/api-schema.ts:121](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L121)

***

### api\_getRecruitmentSchema

```ts
const api_getRecruitmentSchema: ZodObject<object, "strip", ZodTypeAny, object, object>;
```

#### Type declaration

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `id` | `ZodString` | [src/libs/api-schema.ts:88](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L88) |
| `token` | `ZodString` | [src/libs/api-schema.ts:87](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L87) |

#### Defined in

[src/libs/api-schema.ts:86](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L86)

***

### api\_getStudentsSchema

```ts
const api_getStudentsSchema: ZodObject<object, "strip", ZodTypeAny, object, object>;
```

#### Type declaration

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `limit` | `ZodNumber` | [src/libs/api-schema.ts:50](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L50) |
| `token` | `ZodString` | [src/libs/api-schema.ts:49](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L49) |

#### Defined in

[src/libs/api-schema.ts:48](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L48)

***

### api\_getVolunteersFromEventSchema

```ts
const api_getVolunteersFromEventSchema: ZodObject<object, "strip", ZodTypeAny, object, object>;
```

#### Type declaration

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `eventID` | `ZodString` | [src/libs/api-schema.ts:116](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L116) |
| `limit` | `ZodNumber` | [src/libs/api-schema.ts:117](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L117) |
| `offset` | `ZodNumber` | [src/libs/api-schema.ts:118](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L118) |
| `token` | `ZodString` | [src/libs/api-schema.ts:115](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L115) |

#### Defined in

[src/libs/api-schema.ts:114](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L114)

***

### api\_signInSchema

```ts
const api_signInSchema: ZodObject<object, "strip", ZodTypeAny, object, object>;
```

#### Type declaration

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `id` | `ZodString` | [src/libs/api-schema.ts:38](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L38) |
| `password` | `ZodString` | [src/libs/api-schema.ts:39](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L39) |

#### Defined in

[src/libs/api-schema.ts:37](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L37)

***

### api\_signUpSchema

```ts
const api_signUpSchema: ZodObject<object, "strip", ZodTypeAny, object, object>;
```

#### Type declaration

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `id` | `ZodString` | [src/libs/api-schema.ts:43](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L43) |
| `password` | `ZodString` | [src/libs/api-schema.ts:44](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L44) |
| `permissions` | `ZodString` | [src/libs/api-schema.ts:45](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L45) |

#### Defined in

[src/libs/api-schema.ts:42](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L42)

***

### api\_updateRecruitmentSchema

```ts
const api_updateRecruitmentSchema: ZodObject<object, "strip", ZodTypeAny, object, object>;
```

#### Type declaration

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `id` | `ZodString` | [src/libs/api-schema.ts:93](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L93) |
| `recruitment` | `ZodObject`\<`object`, `"strip"`, `ZodTypeAny`, `object`, `object`\> | [src/libs/api-schema.ts:94](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L94) |
| `token` | `ZodString` | [src/libs/api-schema.ts:92](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L92) |

#### Defined in

[src/libs/api-schema.ts:91](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L91)

***

### data\_recruitmentSchema

```ts
const data_recruitmentSchema: ZodObject<object, "strip", ZodTypeAny, object, object>;
```

#### Type declaration

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `additionalNotes` | `ZodOptional`\<`ZodString`\> | [src/libs/api-schema.ts:33](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L33) |
| `department` | `ZodString` | [src/libs/api-schema.ts:28](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L28) |
| `eventName` | `ZodString` | [src/libs/api-schema.ts:30](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L30) |
| `eventTime` | `ZodNumber` | [src/libs/api-schema.ts:31](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L31) |
| `formFilledBy` | `ZodString` | [src/libs/api-schema.ts:29](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L29) |
| `id` | `ZodOptional`\<`ZodString`\> | [src/libs/api-schema.ts:34](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L34) |
| `volunteerHours` | `ZodNumber` | [src/libs/api-schema.ts:32](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L32) |

#### Defined in

[src/libs/api-schema.ts:27](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L27)

## Functions

### checkSchema()

```ts
function checkSchema<T>(data, schema): T extends ZodType<T, ZodTypeDef, T> ? T : never
```

#### Type Parameters

| Type Parameter |
| ------ |
| `T` *extends* `ZodType`\<`unknown`, `ZodTypeDef`, `unknown`\> |

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `data` | `unknown` |
| `schema` | `T` |

#### Returns

`T` *extends* `ZodType`\<`T`, `ZodTypeDef`, `T`\> ? `T` : `never`

#### Defined in

[src/libs/api-schema.ts:18](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L18)

***

### formatZodError()

```ts
function formatZodError(error): object[]
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `error` | `ZodError`\<`any`\> |

#### Returns

`object`[]

#### Defined in

[src/libs/api-schema.ts:3](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L3)

***

### getErrorMsg()

```ts
function getErrorMsg(error): string
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `error` | `ZodError`\<`any`\> |

#### Returns

`string`

#### Defined in

[src/libs/api-schema.ts:12](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/api-schema.ts#L12)
