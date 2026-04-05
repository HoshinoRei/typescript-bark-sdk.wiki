[@hoshinorei/bark-sdk](../wiki/globals) / BarkMessageBuilder

# Class: BarkMessageBuilder

Defined in: [src/lib/BarkMessageBuilder.ts:13](https://github.com/HoshinoRei/typescript-bark-sdk/blob/6d78f13717cfea8286cb418f3345fd8538a3a1a4/src/lib/BarkMessageBuilder.ts#L13)

A class to help build Bark message properly

## Constructors

### Constructor

> **new BarkMessageBuilder**(): `BarkMessageBuilder`

Defined in: [src/lib/BarkMessageBuilder.ts:16](https://github.com/HoshinoRei/typescript-bark-sdk/blob/6d78f13717cfea8286cb418f3345fd8538a3a1a4/src/lib/BarkMessageBuilder.ts#L16)

#### Returns

`BarkMessageBuilder`

## Properties

### barkMessage

> `protected` **barkMessage**: [`BarkMessage`](../wiki/Interface.BarkMessage)

Defined in: [src/lib/BarkMessageBuilder.ts:14](https://github.com/HoshinoRei/typescript-bark-sdk/blob/6d78f13717cfea8286cb418f3345fd8538a3a1a4/src/lib/BarkMessageBuilder.ts#L14)

The Bark message which will be built

## Methods

### archive()

> **archive**(): `BarkMessageBuilder`

Defined in: [src/lib/BarkMessageBuilder.ts:24](https://github.com/HoshinoRei/typescript-bark-sdk/blob/6d78f13717cfea8286cb418f3345fd8538a3a1a4/src/lib/BarkMessageBuilder.ts#L24)

Set the message as archived

#### Returns

`BarkMessageBuilder`

The builder

***

### badge()

> **badge**(`badge`): `BarkMessageBuilder`

Defined in: [src/lib/BarkMessageBuilder.ts:34](https://github.com/HoshinoRei/typescript-bark-sdk/blob/6d78f13717cfea8286cb418f3345fd8538a3a1a4/src/lib/BarkMessageBuilder.ts#L34)

Set the badge property of the message

#### Parameters

##### badge

`number`

#### Returns

`BarkMessageBuilder`

The builder

***

### body()

> **body**(`body`): `BarkMessageBuilder`

Defined in: [src/lib/BarkMessageBuilder.ts:52](https://github.com/HoshinoRei/typescript-bark-sdk/blob/6d78f13717cfea8286cb418f3345fd8538a3a1a4/src/lib/BarkMessageBuilder.ts#L52)

Set the body property of the message

#### Parameters

##### body

`string`

#### Returns

`BarkMessageBuilder`

The builder

***

### build()

> **build**(): [`BarkMessage`](../wiki/Interface.BarkMessage)

Defined in: [src/lib/BarkMessageBuilder.ts:43](https://github.com/HoshinoRei/typescript-bark-sdk/blob/6d78f13717cfea8286cb418f3345fd8538a3a1a4/src/lib/BarkMessageBuilder.ts#L43)

When all the properties is set, use this function to build the message

#### Returns

[`BarkMessage`](../wiki/Interface.BarkMessage)

Bark message

***

### category()

> **category**(`category`): `BarkMessageBuilder`

Defined in: [src/lib/BarkMessageBuilder.ts:62](https://github.com/HoshinoRei/typescript-bark-sdk/blob/6d78f13717cfea8286cb418f3345fd8538a3a1a4/src/lib/BarkMessageBuilder.ts#L62)

Set the category of the message

#### Parameters

##### category

`string`

#### Returns

`BarkMessageBuilder`

The builder

***

### copy()

> **copy**(`copy`): `BarkMessageBuilder`

Defined in: [src/lib/BarkMessageBuilder.ts:72](https://github.com/HoshinoRei/typescript-bark-sdk/blob/6d78f13717cfea8286cb418f3345fd8538a3a1a4/src/lib/BarkMessageBuilder.ts#L72)

Set the copy property of the message

#### Parameters

##### copy

`string`

#### Returns

`BarkMessageBuilder`

The builder

***

### deviceKey()

> **deviceKey**(`deviceKey`): `BarkMessageBuilder`

Defined in: [src/lib/BarkMessageBuilder.ts:82](https://github.com/HoshinoRei/typescript-bark-sdk/blob/6d78f13717cfea8286cb418f3345fd8538a3a1a4/src/lib/BarkMessageBuilder.ts#L82)

Set the device key property of the message

#### Parameters

##### deviceKey

`string`

#### Returns

`BarkMessageBuilder`

The builder

***

### group()

> **group**(`group`): `BarkMessageBuilder`

Defined in: [src/lib/BarkMessageBuilder.ts:92](https://github.com/HoshinoRei/typescript-bark-sdk/blob/6d78f13717cfea8286cb418f3345fd8538a3a1a4/src/lib/BarkMessageBuilder.ts#L92)

Set the group property of the message

#### Parameters

##### group

`string`

#### Returns

`BarkMessageBuilder`

The builder

***

### icon()

> **icon**(`icon`): `BarkMessageBuilder`

Defined in: [src/lib/BarkMessageBuilder.ts:103](https://github.com/HoshinoRei/typescript-bark-sdk/blob/6d78f13717cfea8286cb418f3345fd8538a3a1a4/src/lib/BarkMessageBuilder.ts#L103)

Set the icon property of the message

#### Parameters

##### icon

`string`

#### Returns

`BarkMessageBuilder`

The builder

#### Throws

[BarkMessageError](../wiki/Class.BarkMessageError) if the argument is not a URL

***

### isNotUrlErrorProducer()

> `protected` **isNotUrlErrorProducer**(`argumentName`): [`BarkMessageError`](../wiki/Class.BarkMessageError)

Defined in: [src/lib/BarkMessageBuilder.ts:162](https://github.com/HoshinoRei/typescript-bark-sdk/blob/6d78f13717cfea8286cb418f3345fd8538a3a1a4/src/lib/BarkMessageBuilder.ts#L162)

An error producing function

#### Parameters

##### argumentName

`string`

The name of the argument which is not a URL

#### Returns

[`BarkMessageError`](../wiki/Class.BarkMessageError)

Bark message error

***

### level()

> **level**(`level`): `BarkMessageBuilder`

Defined in: [src/lib/BarkMessageBuilder.ts:117](https://github.com/HoshinoRei/typescript-bark-sdk/blob/6d78f13717cfea8286cb418f3345fd8538a3a1a4/src/lib/BarkMessageBuilder.ts#L117)

Set the level property of the message

#### Parameters

##### level

[`BarkMessageLevel`](../wiki/Enumeration.BarkMessageLevel)

#### Returns

`BarkMessageBuilder`

The builder

***

### sound()

> **sound**(`sound`): `BarkMessageBuilder`

Defined in: [src/lib/BarkMessageBuilder.ts:127](https://github.com/HoshinoRei/typescript-bark-sdk/blob/6d78f13717cfea8286cb418f3345fd8538a3a1a4/src/lib/BarkMessageBuilder.ts#L127)

Set the sound property of the message

#### Parameters

##### sound

[`BarkMessageSound`](../wiki/Enumeration.BarkMessageSound)

#### Returns

`BarkMessageBuilder`

The builder

***

### title()

> **title**(`title`): `BarkMessageBuilder`

Defined in: [src/lib/BarkMessageBuilder.ts:137](https://github.com/HoshinoRei/typescript-bark-sdk/blob/6d78f13717cfea8286cb418f3345fd8538a3a1a4/src/lib/BarkMessageBuilder.ts#L137)

Set the title property of the message

#### Parameters

##### title

`string`

#### Returns

`BarkMessageBuilder`

The builder

***

### url()

> **url**(`url`): `BarkMessageBuilder`

Defined in: [src/lib/BarkMessageBuilder.ts:148](https://github.com/HoshinoRei/typescript-bark-sdk/blob/6d78f13717cfea8286cb418f3345fd8538a3a1a4/src/lib/BarkMessageBuilder.ts#L148)

Set the URL property of the message

#### Parameters

##### url

`string`

#### Returns

`BarkMessageBuilder`

The builder

#### Throws

[BarkMessageError](../wiki/Class.BarkMessageError) if the argument is not a URL
