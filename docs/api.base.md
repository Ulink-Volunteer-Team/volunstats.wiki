[Modules](../wiki/modules) / api/base

# api/base

## Type Aliases

### RouteDataAccessType

```ts
type RouteDataAccessType: object;
```

#### Type declaration

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `authenticationManager` | [`AuthenticationManager`](../wiki/libs.authentication-manager#authenticationmanager) | [api/base.ts:13](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/api/base.ts#L13) |
| `eventsDBManager` | [`EventDBManager`](../wiki/libs.event-db-manager#eventdbmanager) | [api/base.ts:15](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/api/base.ts#L15) |
| `recruitmentDBManager` | [`RecruitmentDBManager`](../wiki/libs.recruitment-db-manager#recruitmentdbmanager) | [api/base.ts:14](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/api/base.ts#L14) |
| `studentDBManager` | [`StudentDBManager`](../wiki/libs.student-db-manager#studentdbmanager) | [api/base.ts:12](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/api/base.ts#L12) |

#### Defined in

[api/base.ts:11](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/api/base.ts#L11)

***

### ServerRouteResolveType

```ts
type ServerRouteResolveType: object;
```

#### Index Signature

 \[`key`: `string`\]: `unknown`

#### Defined in

[api/base.ts:23](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/api/base.ts#L23)

***

### ServerRouteType()

```ts
type ServerRouteType: (req, res, sessionManager, dataSource) => Promise<void>;
```

#### Parameters

| Parameter | Type |
| ------ | ------ |
| `req` | `Request` |
| `res` | `Response` |
| `sessionManager` | [`SessionManger`](../wiki/libs.session-manager#sessionmanger) |
| `dataSource` | [`RouteDataAccessType`](../wiki/api.base#routedataaccesstype) |

#### Returns

`Promise`\<`void`\>

#### Defined in

[api/base.ts:18](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/api/base.ts#L18)

## Variables

### API\_VERSION

```ts
const API_VERSION: "0.0.2" = "0.0.2";
```

#### Defined in

[api/base.ts:21](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/api/base.ts#L21)

## Functions

### APIHandlerConstructor()

```ts
function APIHandlerConstructor<T>(
   name, 
   schema, 
   handler): object
```

Constructs a server route handler for API requests with validation and processing.

#### Type Parameters

| Type Parameter | Description |
| ------ | ------ |
| `T` *extends* `ZodType`\<`any`, `ZodTypeDef`, `any`\> | The type of the payload expected in the request, validated using the provided Zod schema. |

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `name` | `string` | The name of the API endpoint, must match /^[a-zA-Z0-9_-]+$/ regex. |
| `schema` | `T` | Zod schema to validate and parse request data for the endpoint. |
| `handler` | `RouteHandlerType`\<`T`\> | Async function to process the validated request data and return a result. |

#### Returns

`object`

An object containing the name of the endpoint and a handler function that processes API requests.
         The handler function validates the request, manages session and token validation, and processes the request data.

| Name | Type | Defined in |
| ------ | ------ | ------ |
| `handler` | (`req`, `res`, `sessionManager`, `dataSource`) => `Promise`\<`void`\> | [api/base.ts:45](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/api/base.ts#L45) |
| `name` | `string` | [api/base.ts:44](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/api/base.ts#L44) |

#### Defined in

[api/base.ts:41](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/api/base.ts#L41)

***

### checkSchema()

```ts
function checkSchema<T>(data, schema): T extends ZodType<T, ZodTypeDef, T> ? T : never
```

Checks if the given data matches the schema. If the data is valid, it
will be returned as the type specified in the schema. If the data is
invalid, an error will be thrown with the validation error message.

#### Type Parameters

| Type Parameter |
| ------ |
| `T` *extends* `ZodType`\<`unknown`, `ZodTypeDef`, `unknown`\> |

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `data` | `unknown` | The data to validate |
| `schema` | `T` | The schema to validate against |

#### Returns

`T` *extends* `ZodType`\<`T`, `ZodTypeDef`, `T`\> ? `T` : `never`

The validated data, or throws an error if the data is invalid

#### Defined in

[api/base.ts:180](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/api/base.ts#L180)

***

### closeSession()

```ts
function closeSession(
   req, 
   res, 
sessionManager): Promise<void>
```

Handles a close session request.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `req` | `Request`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\> | The request object from the client. |
| `res` | `Response`\<`any`, `Record`\<`string`, `any`\>\> | The response object to send data back to the client. |
| `sessionManager` | [`SessionManger`](../wiki/libs.session-manager#sessionmanger) | Manages sessions for the API requests. |

#### Returns

`Promise`\<`void`\>

A promise that resolves when the request has been handled and a response has been sent.

#### Defined in

[api/base.ts:246](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/api/base.ts#L246)

***

### getErrorMsg()

```ts
function getErrorMsg(error): string
```

Converts a Zod error into a string error message.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `error` | `ZodError`\<`any`\> | The Zod error to convert. |

#### Returns

`string`

A string error message.

#### Defined in

[api/base.ts:165](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/api/base.ts#L165)

***

### handleApiRequest()

```ts
function handleApiRequest<PayloadType>(
   req, 
   res, 
   sessionManager, 
   dataSource, 
   name, 
   apiSchema, 
handler): Promise<void>
```

A template function for handling API requests with session and token validation.

#### Type Parameters

| Type Parameter | Description |
| ------ | ------ |
| `PayloadType` *extends* `ZodType`\<`any`, `ZodTypeDef`, `any`\> | The type of the payload expected in the request, validated using the provided Zod schema. |

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `req` | `Request`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\> | The request object from the client. |
| `res` | `Response`\<`any`, `Record`\<`string`, `any`\>\> | The response object to send data back to the client. |
| `sessionManager` | [`SessionManger`](../wiki/libs.session-manager#sessionmanger) | The session manager object to manage sessions. |
| `dataSource` | [`RouteDataAccessType`](../wiki/api.base#routedataaccesstype) | The data source object containing the necessary data for the API request. |
| `name` | `string` | The name of the API endpoint being handled. |
| `apiSchema` | `PayloadType` | Zod schema to validate and parse request data. |
| `handler` | `RouteHandlerType`\<`PayloadType`\> | Async function to process the validated request data. |

#### Returns

`Promise`\<`void`\>

A promise that resolves when the request has been handled and a response has been sent.

#### Defined in

[api/base.ts:75](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/api/base.ts#L75)

***

### handshake()

```ts
function handshake(
   req, 
   res, 
sessionManager): Promise<void>
```

Handles a handshake request.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `req` | `Request`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\> | The request object from the client. |
| `res` | `Response`\<`any`, `Record`\<`string`, `any`\>\> | The response object to send data back to the client. |
| `sessionManager` | [`SessionManger`](../wiki/libs.session-manager#sessionmanger) | Manages sessions for the API requests. |

#### Returns

`Promise`\<`void`\>

A promise that resolves when the request has been handled and a response has been sent.

#### Defined in

[api/base.ts:213](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/api/base.ts#L213)

***

### heartbeat()

```ts
function heartbeat(_, res): Promise<void>
```

Responds with the current time and the API version.

#### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `_` | `Request`\<`ParamsDictionary`, `any`, `any`, `ParsedQs`, `Record`\<`string`, `any`\>\> | - |
| `res` | `Response`\<`any`, `Record`\<`string`, `any`\>\> | The response object to send data back to the client. |

#### Returns

`Promise`\<`void`\>

A promise that resolves when the request has been handled and a response has been sent.

#### Defined in

[api/base.ts:196](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/api/base.ts#L196)
