[Modules](../wiki/modules) / utils/my-fs

# utils/my-fs

## Functions

### createIfNotExists()

```ts
function createIfNotExists(file): Promise<void>
```

Creates the given file if it does not exist.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `file` | `string` | The path to the file to create |

#### Returns

`Promise`\<`void`\>

A Promise that resolves when the file is created

#### Throws

if there is an error creating the file

#### Defined in

[utils/my-fs.ts:40](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/my-fs.ts#L40)

***

### existFile()

```ts
function existFile(file): Promise<boolean>
```

Checks if a file exists at the specified path.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `file` | `string` | The path to the file to check |

#### Returns

`Promise`\<`boolean`\>

A Promise that resolves to true if the file exists, otherwise false

#### Defined in

[utils/my-fs.ts:30](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/my-fs.ts#L30)

***

### getItems()

```ts
function getItems(dir): Promise<string[]>
```

Retrieves a list of items (files and directories) in the specified directory.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `dir` | `string` | The path to the directory to read. |

#### Returns

`Promise`\<`string`[]\>

A Promise that resolves to an array of item names in the directory.

#### Throws

If there is an error reading the directory.

#### Defined in

[utils/my-fs.ts:67](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/my-fs.ts#L67)

***

### mkdirIfNotExists()

```ts
function mkdirIfNotExists(dir): Promise<void>
```

Creates a directory at the specified path if it does not exist.
If the directory already exists, no error is thrown.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `dir` | `string` | The path to the directory to create. |

#### Returns

`Promise`\<`void`\>

A Promise that resolves when the directory is created or already exists.

#### Throws

If there is an error creating the directory, other than it already existing.

#### Defined in

[utils/my-fs.ts:54](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/my-fs.ts#L54)

***

### readFile()

```ts
function readFile(file): Promise<string>
```

Reads the given file and returns its content as a string.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `file` | `string` | the path to the file to read |

#### Returns

`Promise`\<`string`\>

a Promise that resolves to the content of the file

#### Throws

if the file does not exist or if there is an error reading it

#### Defined in

[utils/my-fs.ts:10](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/my-fs.ts#L10)

***

### writeFile()

```ts
function writeFile(file, data): Promise<void>
```

Writes the given data to the given file.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `file` | `string` | the path to the file to write |
| `data` | `string` | the data to write |

#### Returns

`Promise`\<`void`\>

a Promise that resolves when the write is complete

#### Throws

if there is an error writing the file

#### Defined in

[utils/my-fs.ts:21](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/my-fs.ts#L21)
