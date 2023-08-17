# Class: BarkClient

A class to communicate with Bark server

## Table of contents

### Constructors

- [constructor](../wiki/BarkClient#constructor)

### Methods

- [push](../wiki/BarkClient#push)
- [pushErrorProducer](../wiki/BarkClient#pusherrorproducer)

## Constructors

### constructor

• **new BarkClient**(`serverAddress?`)

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `serverAddress` | `string` | `"https://api.day.app"` |

#### Defined in

[src/lib/BarkClient.ts:13](https://github.com/HoshinoRei/typescript-bark-sdk/blob/6a4eabe/src/lib/BarkClient.ts#L13)

## Methods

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

[src/lib/BarkClient.ts:24](https://github.com/HoshinoRei/typescript-bark-sdk/blob/6a4eabe/src/lib/BarkClient.ts#L24)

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

[src/lib/BarkClient.ts:37](https://github.com/HoshinoRei/typescript-bark-sdk/blob/6a4eabe/src/lib/BarkClient.ts#L37)
