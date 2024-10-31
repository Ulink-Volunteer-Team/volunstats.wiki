[Modules](../wiki/modules) / libs/session-manager

# libs/session-manager

## References

### default

Renames and re-exports [SessionManger](../wiki/libs.session-manager#sessionmanger)

## Classes

### SessionManger

#### Constructors

##### new SessionManger()

```ts
new SessionManger(): SessionManger
```

###### Returns

[`SessionManger`](../wiki/libs.session-manager#sessionmanger)

###### Defined in

[src/libs/session-manager.ts:28](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/session-manager.ts#L28)

#### Properties

| Property | Modifier | Type | Defined in |
| ------ | ------ | ------ | ------ |
| `sessions` | `readonly` | `Map`\<`string`, `SessionInstanceType`\> | [src/libs/session-manager.ts:27](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/session-manager.ts#L27) |

#### Methods

##### closeSession()

```ts
closeSession(id): void
```

Closes a session by removing it from the session map.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | The ID of the session to close. |

###### Returns

`void`

###### Defined in

[src/libs/session-manager.ts:133](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/session-manager.ts#L133)

##### createSession()

```ts
createSession(ip, userPublicKey): string
```

Creates a new session and stores it in the sessions map.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `ip` | `string` | The IP address of the client initiating the session. |
| `userPublicKey` | `string` | The public key of the user for secure communication. |

###### Returns

`string`

The unique session ID generated for the session.

###### Defined in

[src/libs/session-manager.ts:39](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/session-manager.ts#L39)

##### decryptClientData()

```ts
decryptClientData<T>(data, sessionID): Partial<T>
```

Decrypts the given data using the key of the given session ID.

###### Type Parameters

| Type Parameter | Default type |
| ------ | ------ |
| `T` *extends* `ClientDataType` | `ClientDataType` |

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `data` | `string` | The encrypted data to decrypt. |
| `sessionID` | `string` | The ID of the session to retrieve the key for. |

###### Returns

`Partial`\<`T`\>

The decrypted data if the session exists, throws an error otherwise.

###### Defined in

[src/libs/session-manager.ts:98](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/session-manager.ts#L98)

##### encryptClientData()

```ts
encryptClientData<T>(data, sessionID): string
```

Encrypts the given data using the key of the given session ID.

###### Type Parameters

| Type Parameter | Default type |
| ------ | ------ |
| `T` *extends* `ClientDataType` | `ClientDataType` |

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `data` | `T` | The data to encrypt. |
| `sessionID` | `string` | The ID of the session to retrieve the key for. |

###### Returns

`string`

The encrypted data if the session exists, throws an error otherwise.

###### Defined in

[src/libs/session-manager.ts:117](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/session-manager.ts#L117)

##### getSessionData()

```ts
getSessionData(id): SessionInstanceType
```

Gets the session data by ID.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | The ID of the session to retrieve. |

###### Returns

`SessionInstanceType`

The session data if found, otherwise throws an error.

###### Defined in

[src/libs/session-manager.ts:74](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/session-manager.ts#L74)

##### getSessionKey()

```ts
getSessionKey(id): undefined | string
```

Retrieves the encryption key of a session by its ID.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | The ID of the session to retrieve the key for. |

###### Returns

`undefined` \| `string`

The encryption key if the session exists, undefined otherwise.

###### Defined in

[src/libs/session-manager.ts:86](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/session-manager.ts#L86)

##### haveSession()

```ts
haveSession(id): boolean
```

Checks if a session with the given ID exists in the sessions map.
Returns true if the session exists, false otherwise.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `id` | `string` | The ID of the session to check. |

###### Returns

`boolean`

Whether the session exists.

###### Defined in

[src/libs/session-manager.ts:59](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/session-manager.ts#L59)

## Functions

### handshake()

```ts
function handshake(
   manager, 
   userPublicKey, 
   ip): object
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `manager` | [`SessionManger`](../wiki/libs.session-manager#sessionmanger) |
| `userPublicKey` | `string` |
| `ip` | `string` |

#### Returns

`object`

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `data` | `string` | [src/libs/session-manager.ts:21](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/session-manager.ts#L21) |
| `id` | `string` | [src/libs/session-manager.ts:22](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/session-manager.ts#L22) |

#### Defined in

[src/libs/session-manager.ts:17](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/session-manager.ts#L17)
