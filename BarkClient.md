# Class: BarkClient

A class to communicate with Bark server

## Table of contents

### Constructors

- [constructor](../wiki/BarkClient#constructor)

### Methods

- [checkIv](../wiki/BarkClient#checkiv)
- [checkKey](../wiki/BarkClient#checkkey)
- [health](../wiki/BarkClient#health)
- [info](../wiki/BarkClient#info)
- [miscellaneousFunctionErrorProducer](../wiki/BarkClient#miscellaneousfunctionerrorproducer)
- [ping](../wiki/BarkClient#ping)
- [push](../wiki/BarkClient#push)
- [pushEncrypted](../wiki/BarkClient#pushencrypted)
- [pushErrorProducer](../wiki/BarkClient#pusherrorproducer)

## Constructors

### constructor

• **new BarkClient**(`serverAddress?`): [`BarkClient`](../wiki/BarkClient)

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `serverAddress` | `string` | `"https://api.day.app"` |

#### Returns

[`BarkClient`](../wiki/BarkClient)

#### Defined in

[src/lib/BarkClient.ts:18](https://github.com/HoshinoRei/typescript-bark-sdk/blob/5c6dd66/src/lib/BarkClient.ts#L18)

## Methods

### checkIv

▸ **checkIv**(`iv`): `void`

Check if iv is legal when using encrypted push

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `iv` | `string` | iv |

#### Returns

`void`

**`Throws`**

[BarkEncryptionError](../wiki/BarkEncryptionError) when iv is illegal

#### Defined in

[src/lib/BarkClient.ts:214](https://github.com/HoshinoRei/typescript-bark-sdk/blob/5c6dd66/src/lib/BarkClient.ts#L214)

___

### checkKey

▸ **checkKey**(`algorithm`, `key`): `void`

Check if key is legal when using encrypted push

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `algorithm` | [`BarkEncryptedPushAlgorithm`](../wiki/BarkEncryptedPushAlgorithm) | which algorithm to use |
| `key` | `string` | key |

#### Returns

`void`

**`Throws`**

[BarkEncryptionError](../wiki/BarkEncryptionError) when key is illegal

#### Defined in

[src/lib/BarkClient.ts:174](https://github.com/HoshinoRei/typescript-bark-sdk/blob/5c6dd66/src/lib/BarkClient.ts#L174)

___

### health

▸ **health**(): `Promise`\<`void`\>

Check if the Bark server is healthy

#### Returns

`Promise`\<`void`\>

nothing if the Bark server is healthy

**`See`**

[Healthz](https://github.com/Finb/bark-server/blob/master/docs/API_V2.md#healthz)

**`Throws`**

[BarkResponseError](../wiki/BarkResponseError) if the Bark server is unhealthy

#### Defined in

[src/lib/BarkClient.ts:28](https://github.com/HoshinoRei/typescript-bark-sdk/blob/5c6dd66/src/lib/BarkClient.ts#L28)

___

### info

▸ **info**(): `Promise`\<[`BarkInfoResponse`](../wiki/BarkInfoResponse)\>

Get info of Bark server

#### Returns

`Promise`\<[`BarkInfoResponse`](../wiki/BarkInfoResponse)\>

[BarkInfoResponse](../wiki/BarkInfoResponse) info of the Bark server

**`See`**

[Info](https://github.com/Finb/bark-server/blob/master/docs/API_V2.md#info)

**`Throws`**

[BarkResponseError](../wiki/BarkResponseError) if the Bark server does not respond normally

#### Defined in

[src/lib/BarkClient.ts:42](https://github.com/HoshinoRei/typescript-bark-sdk/blob/5c6dd66/src/lib/BarkClient.ts#L42)

___

### miscellaneousFunctionErrorProducer

▸ **miscellaneousFunctionErrorProducer**(`e`): [`BarkResponseError`](../wiki/BarkResponseError)

An error producing function used by miscellaneous function

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `e` | `unknown` | error |

#### Returns

[`BarkResponseError`](../wiki/BarkResponseError)

[BarkResponseError](../wiki/BarkResponseError)

#### Defined in

[src/lib/BarkClient.ts:147](https://github.com/HoshinoRei/typescript-bark-sdk/blob/5c6dd66/src/lib/BarkClient.ts#L147)

___

### ping

▸ **ping**(): `Promise`\<`void`\>

Check if the Bark server is running

#### Returns

`Promise`\<`void`\>

nothing if the Bark server is running

**`See`**

[Ping](https://github.com/Finb/bark-server/blob/master/docs/API_V2.md#ping)

**`Throws`**

[BarkResponseError](../wiki/BarkResponseError) if the Bark server is not running

#### Defined in

[src/lib/BarkClient.ts:72](https://github.com/HoshinoRei/typescript-bark-sdk/blob/5c6dd66/src/lib/BarkClient.ts#L72)

___

### push

▸ **push**(`message`): `Promise`\<`void`\>

Push a message to Bark APP

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `message` | [`BarkMessage`](../wiki/BarkMessage) | bark message |

#### Returns

`Promise`\<`void`\>

nothing if message is sent successfully

**`See`**

[API V2](https://github.com/Finb/bark-server/blob/master/docs/API_V2.md#api-v2)

**`Throws`**

[BarkResponseError](../wiki/BarkResponseError) if message is sent unsuccessfully

#### Defined in

[src/lib/BarkClient.ts:87](https://github.com/HoshinoRei/typescript-bark-sdk/blob/5c6dd66/src/lib/BarkClient.ts#L87)

___

### pushEncrypted

▸ **pushEncrypted**(`deviceKey`, `message`, `algorithm`, `key`, `iv`): `Promise`\<`void`\>

Push a message to Bark APP with encryption

When using encrypted push, you do not need set device key in [BarkMessage](../wiki/BarkMessage)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `deviceKey` | `string` | device key |
| `message` | [`BarkMessage`](../wiki/BarkMessage) | bark message, whose device key is unneeded |
| `algorithm` | [`BarkEncryptedPushAlgorithm`](../wiki/BarkEncryptedPushAlgorithm) | which algorithm to use |
| `key` | `string` | key |
| `iv` | `string` | iv |

#### Returns

`Promise`\<`void`\>

nothing if message is sent successfully

**`See`**

[Encryption](https://bark.day.app/#/en-us/encryption)

**`Throws`**

[BarkResponseError](../wiki/BarkResponseError) if message is sent unsuccessfully

#### Defined in

[src/lib/BarkClient.ts:109](https://github.com/HoshinoRei/typescript-bark-sdk/blob/5c6dd66/src/lib/BarkClient.ts#L109)

___

### pushErrorProducer

▸ **pushErrorProducer**(`e`): [`BarkResponseError`](../wiki/BarkResponseError)

An error producing function used by push function

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `e` | `unknown` | error |

#### Returns

[`BarkResponseError`](../wiki/BarkResponseError)

[BarkResponseError](../wiki/BarkResponseError)

#### Defined in

[src/lib/BarkClient.ts:228](https://github.com/HoshinoRei/typescript-bark-sdk/blob/5c6dd66/src/lib/BarkClient.ts#L228)
