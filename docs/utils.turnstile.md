[Modules](../wiki/modules) / utils/turnstile

# utils/turnstile

## Functions

### checkTurnstile()

```ts
function checkTurnstile(
   token, 
   secretKey, 
   verificationURL, 
logger): Promise<boolean>
```

Verifies the given turnstile token with the given secret key.

#### Parameters

| Parameter | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| `token` | `string` | `undefined` | The turnstile token to verify |
| `secretKey` | `string` | `undefined` | The secret key to verify the token with |
| `verificationURL` | `string` | `"https://challenges.cloudflare.com/turnstile/v0/siteverify"` | The URL to verify the token with. Defaults to the CF Turnstile verification URL. |
| `logger` | `Logger` | `defaultLogger` | - |

#### Returns

`Promise`\<`boolean`\>

Whether the token is valid.

#### Defined in

[utils/turnstile.ts:28](https://github.com/Ulink-Volunteer-Team/statistics-system/blob/main/src/utils/turnstile.ts#L28)
