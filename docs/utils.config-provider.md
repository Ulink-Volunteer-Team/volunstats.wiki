[Modules](../wiki/modules) / utils/config-provider

# utils/config-provider

## References

### default

Renames and re-exports [ConfigProvider](../wiki/utils.config-provider#configprovidert)

## Classes

### ConfigProvider\<T\>

#### Type Parameters

| Type Parameter |
| ------ |
| `T` *extends* `z.ZodType` |

#### Constructors

##### new ConfigProvider()

```ts
new ConfigProvider<T>(schema, defaults): ConfigProvider<T>
```

A class for reading and validating configuration files.

   *

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `schema` | `T` | the Zod schema that defines the shape of the configuration * |
| `defaults` | `Partial`\<`TypeOf`\<`T`\>\> | the default values for the configuration fields |

###### Returns

[`ConfigProvider`](../wiki/utils.config-provider#configprovidert)\<`T`\>

###### Defined in

[utils/config-provider.ts:16](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/config-provider.ts#L16)

#### Methods

##### getConfig()

```ts
getConfig(file): Promise<Required<TypeOf<T>>>
```

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `file` | `string` | the path to the configuration file |

###### Returns

`Promise`\<`Required`\<`TypeOf`\<`T`\>\>\>

a Promise that resolves to a validated configuration object

The configuration object is constructed from the following sources in order of priority:
1. The default values provided in the constructor
2. The values loaded from the configuration file
3. The values set as environment variables (parsed by JSON)

If a value is set in multiple sources, the value from the highest-priority source will be used.

The configuration file is expected to be a YAML file.

If the configuration file does not exist, it will be created with all fields set to their default values.

If a value is set in the configuration file but not in the schema, it will be ignored.

If a value is set in the schema but not in the configuration file, it will use the default value.

If a value is set in the environment variables but not in the schema, it will be ignored.

If a value is set in the schema but not in the environment variables, it will use the default value.

If a value is invalid according to the schema, a z.ZodError will be thrown.

###### Defined in

[utils/config-provider.ts:69](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/config-provider.ts#L69)

##### readConfigFromFile()

```ts
readConfigFromFile(file): Promise<Partial<TypeOf<T>>>
```

Reads a configuration file from the given path.

###### Parameters

| Parameter | Type | Description |
| ------ | ------ | ------ |
| `file` | `string` | the path to the configuration file |

###### Returns

`Promise`\<`Partial`\<`TypeOf`\<`T`\>\>\>

a Promise that resolves to a partial configuration object

If the file does not exist, it will be created with all fields set to their default values.

If the file contains invalid YAML, the promise will be rejected.

If the file contains unknown fields, they will be ignored.

If the file contains fields that are not in the schema, they will be ignored.

###### Defined in

[utils/config-provider.ts:34](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/config-provider.ts#L34)
