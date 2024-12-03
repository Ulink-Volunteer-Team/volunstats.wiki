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

[libs/session-manager.ts:40](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/session-manager.ts#L40)

#### Properties

| Property | Modifier | Type | Defined in |
| ------ | ------ | ------ | ------ |
| `sessions` | `readonly` | `Map`\<`string`, `SessionInstanceType`\> | [libs/session-manager.ts:39](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/session-manager.ts#L39) |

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

[libs/session-manager.ts:163](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/session-manager.ts#L163)

##### createSession()

```ts
createSession(
   ip, 
   secure, 
   userPublicKey?): string
```

Creates a new session and stores it in the sessions map.
Returns the unique session ID generated for the session.

If the session is not encrypted, and the public key is not provided, an error is thrown.

###### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `ip` | `string` | `undefined` | The IP address of the client initiating the session. |
| `secure` | `boolean` | `false` | - |
| `userPublicKey`? | `string` | `undefined` | The public key of the user for secure communication. |

###### Returns

`string`

The unique session ID generated for the session.

###### Defined in

[libs/session-manager.ts:54](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/session-manager.ts#L54)

##### decryptClientData()

```ts
decryptClientData<T>(data, sessionID): any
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

`any`

The decrypted data if the session exists, throws an error otherwise.

###### Defined in

[libs/session-manager.ts:117](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/session-manager.ts#L117)

##### encryptClientData()

```ts
encryptClientData<T>(data, sessionID): string
```

Encrypts the given data using the key of the given session ID.
If the session is not found, it throws an error.
If the session is secure, it does not encrypt the data.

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

[libs/session-manager.ts:143](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/session-manager.ts#L143)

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

[libs/session-manager.ts:93](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/session-manager.ts#L93)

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

[libs/session-manager.ts:105](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/session-manager.ts#L105)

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

[libs/session-manager.ts:78](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/session-manager.ts#L78)

## Functions

### handshake()

```ts
function handshake(
   manager, 
   ip, 
   secure, 
   userPublicKey?): object
```

Creates a new session with the given IP and secure status.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `manager` | [`SessionManger`](../wiki/libs.session-manager#sessionmanger) | The session manager to use. |
| `ip` | `string` | The IP address of the client. |
| `secure` | `boolean` | Whether the session should be encrypted. If true, the session key will not be sent to the client. |
| `userPublicKey`? | `string` | The public key of the client. If secure is true, this must be provided. |

#### Returns

`object`

An object containing the encrypted data to be sent to the client and the ID of the session.

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `data` | `string` | [libs/session-manager.ts:33](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/session-manager.ts#L33) |
| `id` | `string` | [libs/session-manager.ts:34](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/session-manager.ts#L34) |

#### Throws

If secure is false and userPublicKey is not provided.

#### Defined in

[libs/session-manager.ts:29](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/libs/session-manager.ts#L29)
