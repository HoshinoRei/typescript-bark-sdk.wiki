# Class: BarkMessageBuilder

A class to help build Bark message properly

## Table of contents

### Constructors

- [constructor](../wiki/BarkMessageBuilder#constructor)

### Properties

- [barkMessage](../wiki/BarkMessageBuilder#barkmessage)

### Methods

- [archive](../wiki/BarkMessageBuilder#archive)
- [badge](../wiki/BarkMessageBuilder#badge)
- [body](../wiki/BarkMessageBuilder#body)
- [build](../wiki/BarkMessageBuilder#build)
- [category](../wiki/BarkMessageBuilder#category)
- [copy](../wiki/BarkMessageBuilder#copy)
- [deviceKey](../wiki/BarkMessageBuilder#devicekey)
- [group](../wiki/BarkMessageBuilder#group)
- [icon](../wiki/BarkMessageBuilder#icon)
- [isNotUrlErrorProducer](../wiki/BarkMessageBuilder#isnoturlerrorproducer)
- [level](../wiki/BarkMessageBuilder#level)
- [sound](../wiki/BarkMessageBuilder#sound)
- [title](../wiki/BarkMessageBuilder#title)
- [url](../wiki/BarkMessageBuilder#url)

## Constructors

### constructor

• **new BarkMessageBuilder**(): [`BarkMessageBuilder`](../wiki/BarkMessageBuilder)

#### Returns

[`BarkMessageBuilder`](../wiki/BarkMessageBuilder)

#### Defined in

[src/lib/BarkMessageBuilder.ts:16](https://github.com/HoshinoRei/typescript-bark-sdk/blob/7e0c98b/src/lib/BarkMessageBuilder.ts#L16)

## Properties

### barkMessage

• `Protected` **barkMessage**: [`BarkMessage`](../wiki/BarkMessage)

The Bark message which will be built

#### Defined in

[src/lib/BarkMessageBuilder.ts:14](https://github.com/HoshinoRei/typescript-bark-sdk/blob/7e0c98b/src/lib/BarkMessageBuilder.ts#L14)

## Methods

### archive

▸ **archive**(): [`BarkMessageBuilder`](../wiki/BarkMessageBuilder)

Set the message as archived

#### Returns

[`BarkMessageBuilder`](../wiki/BarkMessageBuilder)

The builder

#### Defined in

[src/lib/BarkMessageBuilder.ts:24](https://github.com/HoshinoRei/typescript-bark-sdk/blob/7e0c98b/src/lib/BarkMessageBuilder.ts#L24)

___

### badge

▸ **badge**(`badge`): [`BarkMessageBuilder`](../wiki/BarkMessageBuilder)

Set the badge property of the message

#### Parameters

| Name | Type |
| :------ | :------ |
| `badge` | `number` |

#### Returns

[`BarkMessageBuilder`](../wiki/BarkMessageBuilder)

The builder

#### Defined in

[src/lib/BarkMessageBuilder.ts:34](https://github.com/HoshinoRei/typescript-bark-sdk/blob/7e0c98b/src/lib/BarkMessageBuilder.ts#L34)

___

### body

▸ **body**(`body`): [`BarkMessageBuilder`](../wiki/BarkMessageBuilder)

Set the body property of the message

#### Parameters

| Name | Type |
| :------ | :------ |
| `body` | `string` |

#### Returns

[`BarkMessageBuilder`](../wiki/BarkMessageBuilder)

The builder

#### Defined in

[src/lib/BarkMessageBuilder.ts:52](https://github.com/HoshinoRei/typescript-bark-sdk/blob/7e0c98b/src/lib/BarkMessageBuilder.ts#L52)

___

### build

▸ **build**(): [`BarkMessage`](../wiki/BarkMessage)

When all the properties is set, use this function to build the message

#### Returns

[`BarkMessage`](../wiki/BarkMessage)

Bark message

#### Defined in

[src/lib/BarkMessageBuilder.ts:43](https://github.com/HoshinoRei/typescript-bark-sdk/blob/7e0c98b/src/lib/BarkMessageBuilder.ts#L43)

___

### category

▸ **category**(`category`): [`BarkMessageBuilder`](../wiki/BarkMessageBuilder)

Set the category of the message

#### Parameters

| Name | Type |
| :------ | :------ |
| `category` | `string` |

#### Returns

[`BarkMessageBuilder`](../wiki/BarkMessageBuilder)

The builder

#### Defined in

[src/lib/BarkMessageBuilder.ts:62](https://github.com/HoshinoRei/typescript-bark-sdk/blob/7e0c98b/src/lib/BarkMessageBuilder.ts#L62)

___

### copy

▸ **copy**(`copy`): [`BarkMessageBuilder`](../wiki/BarkMessageBuilder)

Set the copy property of the message

#### Parameters

| Name | Type |
| :------ | :------ |
| `copy` | `string` |

#### Returns

[`BarkMessageBuilder`](../wiki/BarkMessageBuilder)

The builder

#### Defined in

[src/lib/BarkMessageBuilder.ts:72](https://github.com/HoshinoRei/typescript-bark-sdk/blob/7e0c98b/src/lib/BarkMessageBuilder.ts#L72)

___

### deviceKey

▸ **deviceKey**(`deviceKey`): [`BarkMessageBuilder`](../wiki/BarkMessageBuilder)

Set the device key property of the message

#### Parameters

| Name | Type |
| :------ | :------ |
| `deviceKey` | `string` |

#### Returns

[`BarkMessageBuilder`](../wiki/BarkMessageBuilder)

The builder

#### Defined in

[src/lib/BarkMessageBuilder.ts:82](https://github.com/HoshinoRei/typescript-bark-sdk/blob/7e0c98b/src/lib/BarkMessageBuilder.ts#L82)

___

### group

▸ **group**(`group`): [`BarkMessageBuilder`](../wiki/BarkMessageBuilder)

Set the group property of the message

#### Parameters

| Name | Type |
| :------ | :------ |
| `group` | `string` |

#### Returns

[`BarkMessageBuilder`](../wiki/BarkMessageBuilder)

The builder

#### Defined in

[src/lib/BarkMessageBuilder.ts:92](https://github.com/HoshinoRei/typescript-bark-sdk/blob/7e0c98b/src/lib/BarkMessageBuilder.ts#L92)

___

### icon

▸ **icon**(`icon`): [`BarkMessageBuilder`](../wiki/BarkMessageBuilder)

Set the icon property of the message

#### Parameters

| Name | Type |
| :------ | :------ |
| `icon` | `string` |

#### Returns

[`BarkMessageBuilder`](../wiki/BarkMessageBuilder)

The builder

**`Throws`**

[BarkMessageError](../wiki/BarkMessageError) if the argument is not a URL

#### Defined in

[src/lib/BarkMessageBuilder.ts:103](https://github.com/HoshinoRei/typescript-bark-sdk/blob/7e0c98b/src/lib/BarkMessageBuilder.ts#L103)

___

### isNotUrlErrorProducer

▸ **isNotUrlErrorProducer**(`argumentName`): [`BarkMessageError`](../wiki/BarkMessageError)

An error producing function

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `argumentName` | `string` | The name of the argument which is not a URL |

#### Returns

[`BarkMessageError`](../wiki/BarkMessageError)

Bark message error

#### Defined in

[src/lib/BarkMessageBuilder.ts:162](https://github.com/HoshinoRei/typescript-bark-sdk/blob/7e0c98b/src/lib/BarkMessageBuilder.ts#L162)

___

### level

▸ **level**(`level`): [`BarkMessageBuilder`](../wiki/BarkMessageBuilder)

Set the level property of the message

#### Parameters

| Name | Type |
| :------ | :------ |
| `level` | [`BarkMessageLevel`](../wiki/BarkMessageLevel) |

#### Returns

[`BarkMessageBuilder`](../wiki/BarkMessageBuilder)

The builder

#### Defined in

[src/lib/BarkMessageBuilder.ts:117](https://github.com/HoshinoRei/typescript-bark-sdk/blob/7e0c98b/src/lib/BarkMessageBuilder.ts#L117)

___

### sound

▸ **sound**(`sound`): [`BarkMessageBuilder`](../wiki/BarkMessageBuilder)

Set the sound property of the message

#### Parameters

| Name | Type |
| :------ | :------ |
| `sound` | [`BarkMessageSound`](../wiki/BarkMessageSound) |

#### Returns

[`BarkMessageBuilder`](../wiki/BarkMessageBuilder)

The builder

#### Defined in

[src/lib/BarkMessageBuilder.ts:127](https://github.com/HoshinoRei/typescript-bark-sdk/blob/7e0c98b/src/lib/BarkMessageBuilder.ts#L127)

___

### title

▸ **title**(`title`): [`BarkMessageBuilder`](../wiki/BarkMessageBuilder)

Set the title property of the message

#### Parameters

| Name | Type |
| :------ | :------ |
| `title` | `string` |

#### Returns

[`BarkMessageBuilder`](../wiki/BarkMessageBuilder)

The builder

#### Defined in

[src/lib/BarkMessageBuilder.ts:137](https://github.com/HoshinoRei/typescript-bark-sdk/blob/7e0c98b/src/lib/BarkMessageBuilder.ts#L137)

___

### url

▸ **url**(`url`): [`BarkMessageBuilder`](../wiki/BarkMessageBuilder)

Set the URL property of the message

#### Parameters

| Name | Type |
| :------ | :------ |
| `url` | `string` |

#### Returns

[`BarkMessageBuilder`](../wiki/BarkMessageBuilder)

The builder

**`Throws`**

[BarkMessageError](../wiki/BarkMessageError) if the argument is not a URL

#### Defined in

[src/lib/BarkMessageBuilder.ts:148](https://github.com/HoshinoRei/typescript-bark-sdk/blob/7e0c98b/src/lib/BarkMessageBuilder.ts#L148)
