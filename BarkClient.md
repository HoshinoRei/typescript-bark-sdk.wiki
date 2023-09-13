# Class: BarkClient

A class to communicate with Bark server

## Table of contents

### Constructors

- [constructor](../wiki/BarkClient#constructor)

### Methods

- [checkIv](../wiki/BarkClient#checkiv)
- [checkKey](../wiki/BarkClient#checkkey)
- [push](../wiki/BarkClient#push)
- [pushEncrypted](../wiki/BarkClient#pushencrypted)
- [pushErrorProducer](../wiki/BarkClient#pusherrorproducer)

## Constructors

### constructor

• **new BarkClient**(`serverAddress?`)

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `serverAddress` | `string` | `"https://api.day.app"` |

#### Defined in

[src/lib/BarkClient.ts:17](https://github.com/HoshinoRei/typescript-bark-sdk/blob/0e80f17/src/lib/BarkClient.ts#L17)

## Methods

### checkIv

▸ `Protected` **checkIv**(`iv`): `void`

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

[src/lib/BarkClient.ts:129](https://github.com/HoshinoRei/typescript-bark-sdk/blob/0e80f17/src/lib/BarkClient.ts#L129)

___

### checkKey

▸ `Protected` **checkKey**(`algorithm`, `key`): `void`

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

[src/lib/BarkClient.ts:89](https://github.com/HoshinoRei/typescript-bark-sdk/blob/0e80f17/src/lib/BarkClient.ts#L89)

___

### push

▸ **push**(`message`): `Promise`<`void`\>

Push a message to Bark APP

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `message` | [`BarkMessage`](../wiki/BarkMessage) | bark message |

#### Returns

`Promise`<`void`\>

nothing if message is sent successfully

**`See`**

[API V2](https://github.com/Finb/bark-server/blob/master/docs/API_V2.md#api-v2)

**`Throws`**

[BarkResponseError](../wiki/BarkResponseError) if message is sent unsuccessfully

#### Defined in

[src/lib/BarkClient.ts:28](https://github.com/HoshinoRei/typescript-bark-sdk/blob/0e80f17/src/lib/BarkClient.ts#L28)

___

### pushEncrypted

▸ **pushEncrypted**(`devicekey`, `message`, `algorithm`, `key`, `iv`): `Promise`<`void`\>

Push a message to Bark APP with encryption

When using encrypted push, you do not need set device key in [BarkMessage](../wiki/BarkMessage)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `devicekey` | `string` | device key |
| `message` | [`BarkMessage`](../wiki/BarkMessage) | bark message, whose device key is unneeded |
| `algorithm` | [`BarkEncryptedPushAlgorithm`](../wiki/BarkEncryptedPushAlgorithm) | which algorithm to use |
| `key` | `string` | key |
| `iv` | `string` | iv |

#### Returns

`Promise`<`void`\>

nothing if message is sent successfully

**`See`**

[Encryption](https://bark.day.app/#/en-us/encryption)

**`Throws`**

[BarkResponseError](../wiki/BarkResponseError) if message is sent unsuccessfully

#### Defined in

[src/lib/BarkClient.ts:50](https://github.com/HoshinoRei/typescript-bark-sdk/blob/0e80f17/src/lib/BarkClient.ts#L50)

___

### pushErrorProducer

▸ `Protected` **pushErrorProducer**(`e`): [`BarkResponseError`](../wiki/BarkResponseError)

An error producing function used by push function

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `e` | `unknown` | error |

#### Returns

[`BarkResponseError`](../wiki/BarkResponseError)

[BarkResponseError](../wiki/BarkResponseError)

#### Defined in

[src/lib/BarkClient.ts:143](https://github.com/HoshinoRei/typescript-bark-sdk/blob/0e80f17/src/lib/BarkClient.ts#L143)
