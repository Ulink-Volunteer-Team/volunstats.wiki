[Modules](../wiki/modules) / api/database

# api/database

## Variables

### backupToExcel

```ts
const backupToExcel: object;
```

Exports the database to an Excel file.

#### Type declaration

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `handler` | (`req`, `res`, `sessionManager`, `dataSource`) => `Promise`\<`void`\> | [api/base.ts:47](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/api/base.ts#L47) |
| `name` | `string` | [api/base.ts:46](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/api/base.ts#L46) |

#### Param

The path to the file to export to.

#### Defined in

[api/database.ts:9](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/api/database.ts#L9)

***

### default

```ts
default: object[];
```

#### Defined in

[api/database.ts:39](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/api/database.ts#L39)

***

### importFromExcel

```ts
const importFromExcel: object;
```

#### Type declaration

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `handler` | (`req`, `res`, `sessionManager`, `dataSource`) => `Promise`\<`void`\> | [api/base.ts:47](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/api/base.ts#L47) |
| `name` | `string` | [api/base.ts:46](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/api/base.ts#L46) |

#### Defined in

[api/database.ts:25](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/api/database.ts#L25)
