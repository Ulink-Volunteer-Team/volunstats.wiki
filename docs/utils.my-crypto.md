[Modules](../wiki/modules) / utils/my-crypto

# utils/my-crypto

## Functions

### decodeAes256Password()

```ts
function decodeAes256Password(password): object
```

Decodes an AES-256 password, which is a string consisting of a 256-bit key and a 128-bit initialization vector (IV) in hexadecimal representation.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `password` | `string` | The password to decode. |

#### Returns

`object`

An object containing the key and IV, each as a Buffer.

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `iv` | `Buffer` | [src/utils/my-crypto.ts:25](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/my-crypto.ts#L25) |
| `key` | `Buffer` | [src/utils/my-crypto.ts:24](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/my-crypto.ts#L24) |

#### Defined in

[src/utils/my-crypto.ts:20](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/my-crypto.ts#L20)

***

### decryptAes256()

```ts
function decryptAes256(encrypted, password): string
```

Decrypts a base64 encoded string using AES-256 in CBC mode.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `encrypted` | `string` | The encrypted data as a base64 encoded string. |
| `password` | `string` | A string consisting of a 256-bit key and a 128-bit initialization vector (IV) in hexadecimal representation. |

#### Returns

`string`

The decrypted data as a UTF-8 string.

#### Defined in

[src/utils/my-crypto.ts:51](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/my-crypto.ts#L51)

***

### decryptRsa()

```ts
function decryptRsa(encrypted, privateKey): string
```

Decrypts a base64 encoded string using RSA with OAEP padding and SHA-256 hash.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `encrypted` | `string` | The encrypted data as a base64 encoded string. |
| `privateKey` | `string` | The private key in PEM format, base64 encoded. |

#### Returns

`string`

The decrypted data as a UTF-8 string.

#### Defined in

[src/utils/my-crypto.ts:86](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/my-crypto.ts#L86)

***

### encryptAes256()

```ts
function encryptAes256(data, password): string
```

Encrypts a string using AES-256 in CBC mode.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `data` | `string` | The data to encrypt. |
| `password` | `string` | A string consisting of a 256-bit key and a 128-bit initialization vector (IV) in hexadecimal representation. |

#### Returns

`string`

The encrypted data as a base64 encoded string.

#### Defined in

[src/utils/my-crypto.ts:36](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/my-crypto.ts#L36)

***

### encryptRsa()

```ts
function encryptRsa(data, publicKey): string
```

Encrypts a string using RSA with OAEP padding and SHA-256 hash.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `data` | `string` | The data to encrypt as a UTF-8 string. |
| `publicKey` | `string` | The public key in PEM format, base64 encoded. |

#### Returns

`string`

The encrypted data as a base64 encoded string.

#### Defined in

[src/utils/my-crypto.ts:65](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/my-crypto.ts#L65)

***

### generateAes256Password()

```ts
function generateAes256Password(): string
```

Generates a random AES-256 password, which includes a 256-bit key and a 128-bit initialization vector (IV).

#### Returns

`string`

A string consisting of the hexadecimal representation (`<Key><IV>`).

#### Defined in

[src/utils/my-crypto.ts:8](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/my-crypto.ts#L8)

***

### generateRsaKeyPair()

```ts
function generateRsaKeyPair(): object
```

Generates a public-private key pair using RSA with a modulus length of 2048.

#### Returns

`object`

An object containing the public and private keys, each as a PEM encoded string.

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `privateKey` | `string` | [src/utils/my-crypto.ts:117](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/my-crypto.ts#L117) |
| `publicKey` | `string` | [src/utils/my-crypto.ts:117](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/my-crypto.ts#L117) |

#### Defined in

[src/utils/my-crypto.ts:105](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/my-crypto.ts#L105)
