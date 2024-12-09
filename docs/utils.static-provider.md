[Modules](../wiki/modules) / utils/static-provider

# utils/static-provider

## Classes

### StaticProvider

#### Constructors

##### new StaticProvider()

```ts
new StaticProvider(
   app, 
   path, 
   logger): StaticProvider
```

Initializes a StaticProvider instance.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `app` | `Application` | The Express application instance to attach static file serving. |
| `path` | `string` | The directory path where static files are located. |
| `logger` | `Logger` | Logger for logging information and errors. |

###### Returns

[`StaticProvider`](../wiki/utils.static-provider#staticprovider)

###### Defined in

[utils/static-provider.ts:19](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/static-provider.ts#L19)

#### Properties

| Property | Modifier | Type | Defined in |
| ------ | ------ | ------ | ------ |
| `app` | `public` | `Application` | [utils/static-provider.ts:10](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/static-provider.ts#L10) |
| `logger` | `public` | `Logger` | [utils/static-provider.ts:11](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/static-provider.ts#L11) |
| `path` | `readonly` | `string` | [utils/static-provider.ts:9](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/static-provider.ts#L9) |

#### Methods

##### removeServes()

```ts
removeServes(): void
```

Removes the static file serving middleware set up by serve().

It filters out the middleware from the Express app's stack.

###### Returns

`void`

###### Defined in

[utils/static-provider.ts:55](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/static-provider.ts#L55)

##### serve()

```ts
serve(): Promise<void>
```

Sets up static file serving for the provided directory path.
Automatically reloads the static file serving when any file in the directory changes.
Also serves index.html for routes.

###### Returns

`Promise`\<`void`\>

###### Defined in

[utils/static-provider.ts:30](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/static-provider.ts#L30)
