[timscada-core](../README.md) > ["hyperoop"](../modules/_hyperoop_.md) > [Actions](../classes/_hyperoop_.actions.md)

# Class: Actions

Class of hyperoop top-level action

## Type parameters
#### S :  `any`
## Hierarchy

**Actions**

↳  [SubActions](_hyperoop_.subactions.md)

## Index

### Constructors

* [constructor](_hyperoop_.actions.md#constructor)

### Properties

* [History](_hyperoop_.actions.md#history)

### Accessors

* [Remember](_hyperoop_.actions.md#remember)
* [Renderer](_hyperoop_.actions.md#renderer)
* [State](_hyperoop_.actions.md#state)

### Methods

* [init](_hyperoop_.actions.md#init)
* [set](_hyperoop_.actions.md#set)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new Actions**(start: *`S`*, hist?: * `number` &#124; `Hist`*): [Actions](_hyperoop_.actions.md)

*Defined in [hyperoop.ts:70](https://github.com/algebraic-brain/hyperoop/blob/70d54cf/src/hyperoop.ts#L70)*

Construct an `Actions` object

**Parameters:**

| Name | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| start | `S` | - |  state on start |
| `Default value` hist |  `number` &#124; `Hist`|  null |  \`redoundo.Hist\` object implements redo/undo functionality |

**Returns:** [Actions](_hyperoop_.actions.md)

___

## Properties

<a id="history"></a>

###  History

**● History**: *`Hist`*

*Defined in [hyperoop.ts:70](https://github.com/algebraic-brain/hyperoop/blob/70d54cf/src/hyperoop.ts#L70)*

`redoundo.Hist` object implements redo/undo functionality

___

## Accessors

<a id="remember"></a>

###  Remember

getRemember(): `S`

*Defined in [hyperoop.ts:65](https://github.com/algebraic-brain/hyperoop/blob/70d54cf/src/hyperoop.ts#L65)*

state object that remember previous states and has redo/undo functionality

**Returns:** `S`

___
<a id="renderer"></a>

###  Renderer

getRenderer(): [Renderer](_hyperoop_.actions.md#renderer)

*Defined in [hyperoop.ts:67](https://github.com/algebraic-brain/hyperoop/blob/70d54cf/src/hyperoop.ts#L67)*

renderer that should be called for page re-rendering

**Returns:** [Renderer](_hyperoop_.actions.md#renderer)

___
<a id="state"></a>

###  State

getState(): `S`

*Defined in [hyperoop.ts:63](https://github.com/algebraic-brain/hyperoop/blob/70d54cf/src/hyperoop.ts#L63)*

state object

**Returns:** `S`

___

## Methods

<a id="init"></a>

###  init

▸ **init**(r: *[Renderer](_hyperoop_.actions.md#renderer)*): `void`

*Defined in [hyperoop.ts:120](https://github.com/algebraic-brain/hyperoop/blob/70d54cf/src/hyperoop.ts#L120)*

Initialize `Actions` with new renderer

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| r | [Renderer](_hyperoop_.actions.md#renderer) |   |

**Returns:** `void`

___
<a id="set"></a>

###  set

▸ **set**(s: *`Partial`<`S`>*, remember?: *`boolean`*): `void`

*Defined in [hyperoop.ts:88](https://github.com/algebraic-brain/hyperoop/blob/70d54cf/src/hyperoop.ts#L88)*

Partially sets a new state

**Parameters:**

| Name | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| s | `Partial`<`S`> | - |  new state data |
| `Default value` remember | `boolean` | false |  remember previous state using \`redoundo.Hist\` or not? |

**Returns:** `void`

___

