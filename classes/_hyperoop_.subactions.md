[timscada-core](../README.md) > ["hyperoop"](../modules/_hyperoop_.md) > [SubActions](../classes/_hyperoop_.subactions.md)

# Class: SubActions

Class of hyperoop sub-actions

## Type parameters
#### S :  `any`
## Hierarchy

 [Actions](_hyperoop_.actions.md)<`S`>

**↳ SubActions**

## Index

### Constructors

* [constructor](_hyperoop_.subactions.md#constructor)

### Properties

* [History](_hyperoop_.subactions.md#history)

### Accessors

* [Remember](_hyperoop_.subactions.md#remember)
* [Renderer](_hyperoop_.subactions.md#renderer)
* [State](_hyperoop_.subactions.md#state)

### Methods

* [init](_hyperoop_.subactions.md#init)
* [set](_hyperoop_.subactions.md#set)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new SubActions**(start: *`S`*, parent: *[ActionsParentI](../interfaces/_hyperoop_.actionsparenti.md)*): [SubActions](_hyperoop_.subactions.md)

*Overrides [Actions](_hyperoop_.actions.md).[constructor](_hyperoop_.actions.md#constructor)*

*Defined in [hyperoop.ts:129](https://github.com/algebraic-brain/hyperoop/blob/70d54cf/src/hyperoop.ts#L129)*

Constructs `SubActions` object inheriting `History` and `Renderer` from a parent. NOTE! If `SubActions` object created before first rendering then you will need to call it's `init` manually.

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| start | `S` |  state on start |
| parent | [ActionsParentI](../interfaces/_hyperoop_.actionsparenti.md) |  parent \`(Sub)Actions\` object. |

**Returns:** [SubActions](_hyperoop_.subactions.md)

___

## Properties

<a id="history"></a>

###  History

**● History**: *`Hist`*

*Inherited from [Actions](_hyperoop_.actions.md).[History](_hyperoop_.actions.md#history)*

*Defined in [hyperoop.ts:70](https://github.com/algebraic-brain/hyperoop/blob/70d54cf/src/hyperoop.ts#L70)*

`redoundo.Hist` object implements redo/undo functionality

___

## Accessors

<a id="remember"></a>

###  Remember

getRemember(): `S`

*Inherited from [Actions](_hyperoop_.actions.md).[Remember](_hyperoop_.actions.md#remember)*

*Defined in [hyperoop.ts:65](https://github.com/algebraic-brain/hyperoop/blob/70d54cf/src/hyperoop.ts#L65)*

state object that remember previous states and has redo/undo functionality

**Returns:** `S`

___
<a id="renderer"></a>

###  Renderer

getRenderer(): [Renderer](_hyperoop_.subactions.md#renderer)

*Inherited from [Actions](_hyperoop_.actions.md).[Renderer](_hyperoop_.actions.md#renderer)*

*Defined in [hyperoop.ts:67](https://github.com/algebraic-brain/hyperoop/blob/70d54cf/src/hyperoop.ts#L67)*

renderer that should be called for page re-rendering

**Returns:** [Renderer](_hyperoop_.subactions.md#renderer)

___
<a id="state"></a>

###  State

getState(): `S`

*Inherited from [Actions](_hyperoop_.actions.md).[State](_hyperoop_.actions.md#state)*

*Defined in [hyperoop.ts:63](https://github.com/algebraic-brain/hyperoop/blob/70d54cf/src/hyperoop.ts#L63)*

state object

**Returns:** `S`

___

## Methods

<a id="init"></a>

###  init

▸ **init**(r: *[Renderer](_hyperoop_.subactions.md#renderer)*): `void`

*Inherited from [Actions](_hyperoop_.actions.md).[init](_hyperoop_.actions.md#init)*

*Defined in [hyperoop.ts:120](https://github.com/algebraic-brain/hyperoop/blob/70d54cf/src/hyperoop.ts#L120)*

Initialize `Actions` with new renderer

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| r | [Renderer](_hyperoop_.subactions.md#renderer) |   |

**Returns:** `void`

___
<a id="set"></a>

###  set

▸ **set**(s: *`Partial`<`S`>*, remember?: *`boolean`*): `void`

*Inherited from [Actions](_hyperoop_.actions.md).[set](_hyperoop_.actions.md#set)*

*Defined in [hyperoop.ts:88](https://github.com/algebraic-brain/hyperoop/blob/70d54cf/src/hyperoop.ts#L88)*

Partially sets a new state

**Parameters:**

| Name | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| s | `Partial`<`S`> | - |  new state data |
| `Default value` remember | `boolean` | false |  remember previous state using \`redoundo.Hist\` or not? |

**Returns:** `void`

___

