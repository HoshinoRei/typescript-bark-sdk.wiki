# Class: BarkClient

A class to communicate with Bark server

## Table of contents

### Constructors

- [constructor](../wiki/BarkClient#constructor)

### Methods

- [checkIv](../wiki/BarkClient#checkiv)
- [checkKey](../wiki/BarkClient#checkkey)
- [cryptoJsModeAndKeySizeProducer](../wiki/BarkClient#cryptojsmodeandkeysizeproducer)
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

[src/lib/BarkClient.ts:20](https://github.com/HoshinoRei/typescript-bark-sdk/blob/046992a/src/lib/BarkClient.ts#L20)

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

[src/lib/BarkClient.ts:265](https://github.com/HoshinoRei/typescript-bark-sdk/blob/046992a/src/lib/BarkClient.ts#L265)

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

[src/lib/BarkClient.ts:225](https://github.com/HoshinoRei/typescript-bark-sdk/blob/046992a/src/lib/BarkClient.ts#L225)

___

### cryptoJsModeAndKeySizeProducer

▸ **cryptoJsModeAndKeySizeProducer**(`algorithm`): `Object`

Produces the CryptoJS mode and key size based on the provided algorithm.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `algorithm` | [`BarkEncryptedPushAlgorithm`](../wiki/BarkEncryptedPushAlgorithm) | The BarkEncryptedPushAlgorithm to extract mode and key size from. |

#### Returns

`Object`

An object containing the mode (CBC or ECB) and keySize (128, 192, or 256).

| Name | Type |
| :------ | :------ |
| `keySize` | `number` |
| `mode` | `BlockCipherMode` |

**`Throws`**

if the algorithm does not have a valid key size or CryptoJS mode.

#### Defined in

[src/lib/BarkClient.ts:156](https://github.com/HoshinoRei/typescript-bark-sdk/blob/046992a/src/lib/BarkClient.ts#L156)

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

[src/lib/BarkClient.ts:30](https://github.com/HoshinoRei/typescript-bark-sdk/blob/046992a/src/lib/BarkClient.ts#L30)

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

[src/lib/BarkClient.ts:44](https://github.com/HoshinoRei/typescript-bark-sdk/blob/046992a/src/lib/BarkClient.ts#L44)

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

[src/lib/BarkClient.ts:198](https://github.com/HoshinoRei/typescript-bark-sdk/blob/046992a/src/lib/BarkClient.ts#L198)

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

[src/lib/BarkClient.ts:74](https://github.com/HoshinoRei/typescript-bark-sdk/blob/046992a/src/lib/BarkClient.ts#L74)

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

[src/lib/BarkClient.ts:89](https://github.com/HoshinoRei/typescript-bark-sdk/blob/046992a/src/lib/BarkClient.ts#L89)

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

[src/lib/BarkClient.ts:111](https://github.com/HoshinoRei/typescript-bark-sdk/blob/046992a/src/lib/BarkClient.ts#L111)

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

[src/lib/BarkClient.ts:279](https://github.com/HoshinoRei/typescript-bark-sdk/blob/046992a/src/lib/BarkClient.ts#L279)
