[@hoshinorei/bark-sdk](../wiki/globals) / BarkClient

# Class: BarkClient

Defined in: [src/lib/BarkClient.ts:19](https://github.com/HoshinoRei/typescript-bark-sdk/blob/6d78f13717cfea8286cb418f3345fd8538a3a1a4/src/lib/BarkClient.ts#L19)

A class to communicate with Bark server

## Constructors

### Constructor

> **new BarkClient**(`serverAddress?`): `BarkClient`

Defined in: [src/lib/BarkClient.ts:20](https://github.com/HoshinoRei/typescript-bark-sdk/blob/6d78f13717cfea8286cb418f3345fd8538a3a1a4/src/lib/BarkClient.ts#L20)

#### Parameters

##### serverAddress?

`string` = `"https://api.day.app"`

#### Returns

`BarkClient`

## Methods

### checkIv()

> `protected` **checkIv**(`iv`): `void`

Defined in: [src/lib/BarkClient.ts:265](https://github.com/HoshinoRei/typescript-bark-sdk/blob/6d78f13717cfea8286cb418f3345fd8538a3a1a4/src/lib/BarkClient.ts#L265)

Check if iv is legal when using encrypted push

#### Parameters

##### iv

`string`

iv

#### Returns

`void`

#### Throws

[BarkEncryptionError](../wiki/Class.BarkEncryptionError) when iv is illegal

***

### checkKey()

> `protected` **checkKey**(`algorithm`, `key`): `void`

Defined in: [src/lib/BarkClient.ts:225](https://github.com/HoshinoRei/typescript-bark-sdk/blob/6d78f13717cfea8286cb418f3345fd8538a3a1a4/src/lib/BarkClient.ts#L225)

Check if key is legal when using encrypted push

#### Parameters

##### algorithm

[`BarkEncryptedPushAlgorithm`](../wiki/Enumeration.BarkEncryptedPushAlgorithm)

which algorithm to use

##### key

`string`

key

#### Returns

`void`

#### Throws

[BarkEncryptionError](../wiki/Class.BarkEncryptionError) when key is illegal

***

### cryptoJsModeAndKeySizeProducer()

> `protected` **cryptoJsModeAndKeySizeProducer**(`algorithm`): `object`

Defined in: [src/lib/BarkClient.ts:156](https://github.com/HoshinoRei/typescript-bark-sdk/blob/6d78f13717cfea8286cb418f3345fd8538a3a1a4/src/lib/BarkClient.ts#L156)

Produces the CryptoJS mode and key size based on the provided algorithm.

#### Parameters

##### algorithm

[`BarkEncryptedPushAlgorithm`](../wiki/Enumeration.BarkEncryptedPushAlgorithm)

The BarkEncryptedPushAlgorithm to extract mode and key size from.

#### Returns

`object`

An object containing the mode (CBC or ECB) and keySize (128, 192, or 256).

##### keySize

> **keySize**: `number`

##### mode

> **mode**: `BlockCipherMode`

#### Throws

if the algorithm does not have a valid key size or CryptoJS mode.

***

### health()

> **health**(): `Promise`<`void`>

Defined in: [src/lib/BarkClient.ts:30](https://github.com/HoshinoRei/typescript-bark-sdk/blob/6d78f13717cfea8286cb418f3345fd8538a3a1a4/src/lib/BarkClient.ts#L30)

Check if the Bark server is healthy

#### Returns

`Promise`<`void`>

nothing if the Bark server is healthy

#### See

[Healthz](https://github.com/Finb/bark-server/blob/master/docs/API_V2.md#healthz)

#### Throws

[BarkResponseError](../wiki/Class.BarkResponseError) if the Bark server is unhealthy

***

### info()

> **info**(): `Promise`<[`BarkInfoResponse`](../wiki/Interface.BarkInfoResponse)>

Defined in: [src/lib/BarkClient.ts:44](https://github.com/HoshinoRei/typescript-bark-sdk/blob/6d78f13717cfea8286cb418f3345fd8538a3a1a4/src/lib/BarkClient.ts#L44)

Get info of Bark server

#### Returns

`Promise`<[`BarkInfoResponse`](../wiki/Interface.BarkInfoResponse)>

[BarkInfoResponse](../wiki/Interface.BarkInfoResponse) info of the Bark server

#### See

[Info](https://github.com/Finb/bark-server/blob/master/docs/API_V2.md#info)

#### Throws

[BarkResponseError](../wiki/Class.BarkResponseError) if the Bark server does not respond normally

***

### miscellaneousFunctionErrorProducer()

> `protected` **miscellaneousFunctionErrorProducer**(`e`): [`BarkResponseError`](../wiki/Class.BarkResponseError)

Defined in: [src/lib/BarkClient.ts:198](https://github.com/HoshinoRei/typescript-bark-sdk/blob/6d78f13717cfea8286cb418f3345fd8538a3a1a4/src/lib/BarkClient.ts#L198)

An error producing function used by miscellaneous function

#### Parameters

##### e

`unknown`

error

#### Returns

[`BarkResponseError`](../wiki/Class.BarkResponseError)

[BarkResponseError](../wiki/Class.BarkResponseError)

***

### ping()

> **ping**(): `Promise`<`void`>

Defined in: [src/lib/BarkClient.ts:74](https://github.com/HoshinoRei/typescript-bark-sdk/blob/6d78f13717cfea8286cb418f3345fd8538a3a1a4/src/lib/BarkClient.ts#L74)

Check if the Bark server is running

#### Returns

`Promise`<`void`>

nothing if the Bark server is running

#### See

[Ping](https://github.com/Finb/bark-server/blob/master/docs/API_V2.md#ping)

#### Throws

[BarkResponseError](../wiki/Class.BarkResponseError) if the Bark server is not running

***

### push()

> **push**(`message`): `Promise`<`void`>

Defined in: [src/lib/BarkClient.ts:89](https://github.com/HoshinoRei/typescript-bark-sdk/blob/6d78f13717cfea8286cb418f3345fd8538a3a1a4/src/lib/BarkClient.ts#L89)

Push a message to Bark APP

#### Parameters

##### message

[`BarkMessage`](../wiki/Interface.BarkMessage)

bark message

#### Returns

`Promise`<`void`>

nothing if message is sent successfully

#### See

[API V2](https://github.com/Finb/bark-server/blob/master/docs/API_V2.md#api-v2)

#### Throws

[BarkResponseError](../wiki/Class.BarkResponseError) if message is sent unsuccessfully

***

### pushEncrypted()

> **pushEncrypted**(`deviceKey`, `message`, `algorithm`, `key`, `iv`): `Promise`<`void`>

Defined in: [src/lib/BarkClient.ts:111](https://github.com/HoshinoRei/typescript-bark-sdk/blob/6d78f13717cfea8286cb418f3345fd8538a3a1a4/src/lib/BarkClient.ts#L111)

Push a message to Bark APP with encryption

When using encrypted push, you do not need set device key in [BarkMessage](../wiki/Interface.BarkMessage)

#### Parameters

##### deviceKey

`string`

device key

##### message

[`BarkMessage`](../wiki/Interface.BarkMessage)

bark message, whose device key is unneeded

##### algorithm

[`BarkEncryptedPushAlgorithm`](../wiki/Enumeration.BarkEncryptedPushAlgorithm)

which algorithm to use

##### key

`string`

key

##### iv

`string`

iv

#### Returns

`Promise`<`void`>

nothing if message is sent successfully

#### See

[Encryption](https://bark.day.app/#/en-us/encryption)

#### Throws

[BarkResponseError](../wiki/Class.BarkResponseError) if message is sent unsuccessfully

***

### pushErrorProducer()

> `protected` **pushErrorProducer**(`e`): [`BarkResponseError`](../wiki/Class.BarkResponseError)

Defined in: [src/lib/BarkClient.ts:279](https://github.com/HoshinoRei/typescript-bark-sdk/blob/6d78f13717cfea8286cb418f3345fd8538a3a1a4/src/lib/BarkClient.ts#L279)

An error producing function used by push function

#### Parameters

##### e

`unknown`

error

#### Returns

[`BarkResponseError`](../wiki/Class.BarkResponseError)

[BarkResponseError](../wiki/Class.BarkResponseError)
