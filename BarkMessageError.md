# Class: BarkMessageError

Bark message error

## Hierarchy

- `Error`

  ↳ **`BarkMessageError`**

## Table of contents

### Constructors

- [constructor](../wiki/BarkMessageError#constructor)

### Properties

- [cause](../wiki/BarkMessageError#cause)
- [message](../wiki/BarkMessageError#message)
- [name](../wiki/BarkMessageError#name)
- [stack](../wiki/BarkMessageError#stack)
- [type](../wiki/BarkMessageError#type)
- [prepareStackTrace](../wiki/BarkMessageError#preparestacktrace)
- [stackTraceLimit](../wiki/BarkMessageError#stacktracelimit)

### Methods

- [captureStackTrace](../wiki/BarkMessageError#capturestacktrace)

## Constructors

### constructor

• **new BarkMessageError**(`type`, `message`, `cause?`): [`BarkMessageError`](../wiki/BarkMessageError)

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`IS_NOT_URL`](../wiki/BarkMessageErrorType#is_not_url) |
| `message` | `string` |
| `cause?` | `Error` |

#### Returns

[`BarkMessageError`](../wiki/BarkMessageError)

#### Overrides

Error.constructor

#### Defined in

[src/model/error/BarkMessageError.ts:14](https://github.com/HoshinoRei/typescript-bark-sdk/blob/046992a/src/model/error/BarkMessageError.ts#L14)

## Properties

### cause

• `Optional` **cause**: `Error`

#### Defined in

[src/model/error/BarkMessageError.ts:12](https://github.com/HoshinoRei/typescript-bark-sdk/blob/046992a/src/model/error/BarkMessageError.ts#L12)

___

### message

• **message**: `string`

#### Overrides

Error.message

#### Defined in

[src/model/error/BarkMessageError.ts:11](https://github.com/HoshinoRei/typescript-bark-sdk/blob/046992a/src/model/error/BarkMessageError.ts#L11)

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

• **type**: [`IS_NOT_URL`](../wiki/BarkMessageErrorType#is_not_url)

#### Defined in

[src/model/error/BarkMessageError.ts:10](https://github.com/HoshinoRei/typescript-bark-sdk/blob/046992a/src/model/error/BarkMessageError.ts#L10)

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
