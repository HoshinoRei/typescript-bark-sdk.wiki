# Class: BarkResponseError

Bark response error

## Hierarchy

- `Error`

  ↳ **`BarkResponseError`**

## Table of contents

### Constructors

- [constructor](../wiki/BarkResponseError#constructor)

### Properties

- [cause](../wiki/BarkResponseError#cause)
- [message](../wiki/BarkResponseError#message)
- [name](../wiki/BarkResponseError#name)
- [stack](../wiki/BarkResponseError#stack)
- [type](../wiki/BarkResponseError#type)
- [prepareStackTrace](../wiki/BarkResponseError#preparestacktrace)
- [stackTraceLimit](../wiki/BarkResponseError#stacktracelimit)

### Methods

- [captureStackTrace](../wiki/BarkResponseError#capturestacktrace)

## Constructors

### constructor

• **new BarkResponseError**(`type`, `message`, `cause?`): [`BarkResponseError`](../wiki/BarkResponseError)

#### Parameters

| Name | Type |
| :------ | :------ |
| `type` | [`BarkResponseErrorType`](../wiki/BarkResponseErrorType) |
| `message` | `string` |
| `cause?` | `Error` |

#### Returns

[`BarkResponseError`](../wiki/BarkResponseError)

#### Overrides

Error.constructor

#### Defined in

[src/model/error/BarkResponseError.ts:14](https://github.com/HoshinoRei/typescript-bark-sdk/blob/99897ae/src/model/error/BarkResponseError.ts#L14)

## Properties

### cause

• `Optional` **cause**: `Error`

#### Defined in

[src/model/error/BarkResponseError.ts:12](https://github.com/HoshinoRei/typescript-bark-sdk/blob/99897ae/src/model/error/BarkResponseError.ts#L12)

___

### message

• **message**: `string`

#### Overrides

Error.message

#### Defined in

[src/model/error/BarkResponseError.ts:11](https://github.com/HoshinoRei/typescript-bark-sdk/blob/99897ae/src/model/error/BarkResponseError.ts#L11)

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

• **type**: [`BarkResponseErrorType`](../wiki/BarkResponseErrorType)

#### Defined in

[src/model/error/BarkResponseError.ts:10](https://github.com/HoshinoRei/typescript-bark-sdk/blob/99897ae/src/model/error/BarkResponseError.ts#L10)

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
