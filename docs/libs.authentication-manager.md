[Modules](../wiki/modules) / libs/authentication-manager

# libs/authentication-manager

## References

### default

Renames and re-exports [AuthenticationManager](../wiki/libs.authentication-manager#authenticationmanager)

## Classes

### AuthenticationManager

#### Constructors

##### new AuthenticationManager()

```ts
new AuthenticationManager(
   db, 
   initCallback?, 
   config?): AuthenticationManager
```

Constructs a new AuthenticationManager instance.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `db` | [`DatabaseWrapper`](../wiki/utils.sqlite-wrapper#databasewrapper) | The DatabaseWrapper instance to be used for database operations. |
| `initCallback`? | () => `void` | A callback function to be called after the database table is ready. |
| `config`? | `Partial`\<`AuthenticationManagerConfig`\> | - |

###### Returns

[`AuthenticationManager`](../wiki/libs.authentication-manager#authenticationmanager)

###### Defined in

[libs/authentication-manager.ts:46](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/authentication-manager.ts#L46)

#### Properties

| Property | Modifier | Type | Default value | Defined in |
| ------ | ------ | ------ | ------ | ------ |
| `db` | `public` | [`DatabaseWrapper`](../wiki/utils.sqlite-wrapper#databasewrapper) | `undefined` | [libs/authentication-manager.ts:33](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/authentication-manager.ts#L33) |
| `tableName` | `readonly` | `"authentication"` | `"authentication"` | [libs/authentication-manager.ts:39](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/authentication-manager.ts#L39) |

#### Methods

##### addUser()

```ts
addUser(
   id, 
   password, 
   permissions, 
turnstileToken): Promise<void>
```

Adds a new user to the database with a hashed password.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | The id to add |
| `password` | `string` | The plain-text password |
| `permissions` | `string` | The permission of the user (not implemented) |
| `turnstileToken` | `string` | - |

###### Returns

`Promise`\<`void`\>

###### Defined in

[libs/authentication-manager.ts:186](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/authentication-manager.ts#L186)

##### deleteUser()

```ts
deleteUser(id): Promise<void>
```

Deletes a user from the database.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | The id to delete |

###### Returns

`Promise`\<`void`\>

###### Defined in

[libs/authentication-manager.ts:212](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/authentication-manager.ts#L212)

##### generateHash()

```ts
generateHash(password): Promise<string>
```

Generates a hash from the password using bcrypt

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `password` | `string` | The plain-text password |

###### Returns

`Promise`\<`string`\>

Hashed password

###### Defined in

[libs/authentication-manager.ts:82](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/authentication-manager.ts#L82)

##### generateToken()

```ts
generateToken(payload): string
```

Generates a JWT token for the user with the given payload.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `payload` | `string` | The payload (id) to sign |

###### Returns

`string`

The generated token

###### Defined in

[libs/authentication-manager.ts:130](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/authentication-manager.ts#L130)

##### getUserPermissions()

```ts
getUserPermissions(id): Promise<string>
```

Retrieves the permissions of a user

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | The id of the user whose permissions to retrieve |

###### Returns

`Promise`\<`string`\>

The permission of the user, or a rejected promise if the user does not exist

###### Defined in

[libs/authentication-manager.ts:202](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/authentication-manager.ts#L202)

##### haveMatchingUser()

```ts
haveMatchingUser(id, password): Promise<boolean>
```

Checks if a user exists with the matching id and password.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | The id to authenticate |
| `password` | `string` | The plain-text password to check |

###### Returns

`Promise`\<`boolean`\>

Whether a matching user is found

###### Defined in

[libs/authentication-manager.ts:102](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/authentication-manager.ts#L102)

##### haveUser()

```ts
haveUser(id): Promise<boolean>
```

Checks if a user with the given id exists in the database.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | The id to check |

###### Returns

`Promise`\<`boolean`\>

Whether the user exists

###### Defined in

[libs/authentication-manager.ts:156](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/authentication-manager.ts#L156)

##### login()

```ts
login(
   id, 
   password, 
turnstileToken): Promise<string>
```

Login a user, returns the token

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | The id to login |
| `password` | `string` | The corresponding password |
| `turnstileToken` | `string` | - |

###### Returns

`Promise`\<`string`\>

Token generated, expires in 1 day

###### Defined in

[libs/authentication-manager.ts:117](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/authentication-manager.ts#L117)

##### updatePassword()

```ts
updatePassword(id, password): Promise<void>
```

Updates the password for a given user.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | The id whose password to update |
| `password` | `string` | The new plain-text password |

###### Returns

`Promise`\<`void`\>

###### Defined in

[libs/authentication-manager.ts:166](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/authentication-manager.ts#L166)

##### verifyHash()

```ts
verifyHash(password, hash): Promise<boolean>
```

Verifies if the given password matches the given hash.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `password` | `string` | The plain-text password to verify |
| `hash` | `string` | The hash to compare against |

###### Returns

`Promise`\<`boolean`\>

Whether the password matches the hash

###### Defined in

[libs/authentication-manager.ts:92](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/authentication-manager.ts#L92)

##### verifyToken()

```ts
verifyToken(payload, token): boolean
```

Verifies that a given token matches the given payload （the id).

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `payload` | `string` | The expected payload of the token |
| `token` | `string` | The token to verify |

###### Returns

`boolean`

Whether the token matches the payload

###### Defined in

[libs/authentication-manager.ts:141](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/authentication-manager.ts#L141)
