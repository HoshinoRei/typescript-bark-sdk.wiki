# Class: BarkEncryptionError

Bark encryption error

## Hierarchy

- `Error`

  ↳ **`BarkEncryptionError`**

## Table of contents

### Constructors

- [constructor](../wiki/BarkEncryptionError#constructor)

### Properties

- [cause](../wiki/BarkEncryptionError#cause)
- [message](../wiki/BarkEncryptionError#message)
- [name](../wiki/BarkEncryptionError#name)
- [stack](../wiki/BarkEncryptionError#stack)
- [type](../wiki/BarkEncryptionError#type)
- [prepareStackTrace](../wiki/BarkEncryptionError#preparestacktrace)
- [stackTraceLimit](../wiki/BarkEncryptionError#stacktracelimit)

### Methods

- [captureStackTrace](../wiki/BarkEncryptionError#capturestacktrace)

## Constructors

### constructor

• **new BarkEncryptionError**(`type`, `message`, `cause?`): [`BarkEncryptionError`](../wiki/BarkEncryptionError)

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`BarkEncryptionErrorType`](../wiki/BarkEncryptionErrorType) |
| `message` | `string` |
| `cause?` | `Error` |

#### Returns

[`BarkEncryptionError`](../wiki/BarkEncryptionError)

#### Overrides

Error.constructor

#### Defined in

[src/model/error/BarkEncryptionError.ts:14](https://github.com/HoshinoRei/typescript-bark-sdk/blob/99897ae/src/model/error/BarkEncryptionError.ts#L14)

## Properties

### cause

• `Optional` **cause**: `Error`

#### Defined in

[src/model/error/BarkEncryptionError.ts:12](https://github.com/HoshinoRei/typescript-bark-sdk/blob/99897ae/src/model/error/BarkEncryptionError.ts#L12)

___

### message

• **message**: `string`

#### Overrides

Error.message

#### Defined in

[src/model/error/BarkEncryptionError.ts:11](https://github.com/HoshinoRei/typescript-bark-sdk/blob/99897ae/src/model/error/BarkEncryptionError.ts#L11)

___

### name

• **name**: `string`

#### Inherited from

Error.name

#### Defined in

node_modules/.pnpm/typescript@5.3.2/node_modules/typescript/lib/lib.es5.d.ts:1075

___

### stack

• `Optional` **stack**: `string`

#### Inherited from

Error.stack

#### Defined in

node_modules/.pnpm/typescript@5.3.2/node_modules/typescript/lib/lib.es5.d.ts:1077

___

### type

• **type**: [`BarkEncryptionErrorType`](../wiki/BarkEncryptionErrorType)

#### Defined in

[src/model/error/BarkEncryptionError.ts:10](https://github.com/HoshinoRei/typescript-bark-sdk/blob/99897ae/src/model/error/BarkEncryptionError.ts#L10)

___

### prepareStackTrace

▪ `Static` `Optional` **prepareStackTrace**: (`err`: `Error`, `stackTraces`: `CallSite`[]) => `any`

#### Type declaration

▸ (`err`, `stackTraces`): `any`

Optional override for formatting stack traces

##### Parameters

| Name | Type |
| :------ | :------ |
| `err` | `Error` |
| `stackTraces` | `CallSite`[] |

##### Returns

`any`

**`See`**

https://v8.dev/docs/stack-trace-api#customizing-stack-traces

#### Inherited from

Error.prepareStackTrace

#### Defined in

node_modules/.pnpm/@types+node@20.10.3/node_modules/@types/node/globals.d.ts:28

___

### stackTraceLimit

▪ `Static` **stackTraceLimit**: `number`

#### Inherited from

Error.stackTraceLimit

#### Defined in

node_modules/.pnpm/@types+node@20.10.3/node_modules/@types/node/globals.d.ts:30

## Methods

### captureStackTrace

▸ **captureStackTrace**(`targetObject`, `constructorOpt?`): `void`

Create .stack property on a target object

#### Parameters

| Name | Type |
| :------ | :------ |
| `targetObject` | `object` |
| `constructorOpt?` | `Function` |

#### Returns

`void`

#### Inherited from

Error.captureStackTrace

#### Defined in

node_modules/.pnpm/@types+node@20.10.3/node_modules/@types/node/globals.d.ts:21
