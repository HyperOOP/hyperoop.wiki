[timscada-core](README) > ["hyperoop"](hyperoop) > [SubActions](subactions)

# Class: SubActions

Class of hyperoop sub-actions

## Type parameters
#### S :  `any`
## Hierarchy

 [Actions](hyperoop_actions)<`S`>

**↳ SubActions**

## Index

### Constructors

* [constructor](subactions#constructor)

### Properties

* [History](subactions)history)

### Accessors

* [Remember](subactions)remember)
* [Renderer](subactions)renderer)
* [State](subactions)state)

### Methods

* [init](subactions)init)
* [set](subactions)set)

---

## Constructors

<a id="constructor"></a>

###  constructor

⊕ **new SubActions**(start: *`S`*, parent: *[ActionsParentI](actionsparenti)*): [SubActions](subactions)

*Overrides [Actions](hyperoop_actions).[constructor](hyperoop_actions)constructor)*

*Defined in [hyperoop.ts:129](https://github.com/algebraic-brain/hyperoop/blob/70d54cf/src/hyperoop.ts#L129)*

Constructs `SubActions` object inheriting `History` and `Renderer` from a parent. NOTE! If `SubActions` object created before first rendering then you will need to call it's `init` manually.

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| start | `S` |  state on start |
| parent | [ActionsParentI](actionsparenti) |  parent \`(Sub)Actions\` object. |

**Returns:** [SubActions](subactions)

___

## Properties

<a id="history"></a>

###  History

**● History**: *`Hist`*

*Inherited from [Actions](hyperoop_actions).[History](hyperoop_actions)history)*

*Defined in [hyperoop.ts:70](https://github.com/algebraic-brain/hyperoop/blob/70d54cf/src/hyperoop.ts#L70)*

`redoundo.Hist` object implements redo/undo functionality

___

## Accessors

<a id="remember"></a>

###  Remember

getRemember(): `S`

*Inherited from [Actions](hyperoop_actions).[Remember](hyperoop_actions)remember)*

*Defined in [hyperoop.ts:65](https://github.com/algebraic-brain/hyperoop/blob/70d54cf/src/hyperoop.ts#L65)*

state object that remember previous states and has redo/undo functionality

**Returns:** `S`

___
<a id="renderer"></a>

###  Renderer

getRenderer(): [Renderer](subactions)renderer)

*Inherited from [Actions](hyperoop_actions).[Renderer](hyperoop_actions)renderer)*

*Defined in [hyperoop.ts:67](https://github.com/algebraic-brain/hyperoop/blob/70d54cf/src/hyperoop.ts#L67)*

renderer that should be called for page re-rendering

**Returns:** [Renderer](subactions)renderer)

___
<a id="state"></a>

###  State

getState(): `S`

*Inherited from [Actions](hyperoop_actions).[State](hyperoop_actions)state)*

*Defined in [hyperoop.ts:63](https://github.com/algebraic-brain/hyperoop/blob/70d54cf/src/hyperoop.ts#L63)*

state object

**Returns:** `S`

___

## Methods

<a id="init"></a>

###  init

▸ **init**(r: *[Renderer](subactions)renderer)*): `void`

*Inherited from [Actions](hyperoop_actions).[init](hyperoop_actions)init)*

*Defined in [hyperoop.ts:120](https://github.com/algebraic-brain/hyperoop/blob/70d54cf/src/hyperoop.ts#L120)*

Initialize `Actions` with new renderer

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| r | [Renderer](subactions)renderer) |   |

**Returns:** `void`

___
<a id="set"></a>

###  set

▸ **set**(s: *`Partial`<`S`>*, remember?: *`boolean`*): `void`

*Inherited from [Actions](hyperoop_actions).[set](hyperoop_actions)set)*

*Defined in [hyperoop.ts:88](https://github.com/algebraic-brain/hyperoop/blob/70d54cf/src/hyperoop.ts#L88)*

Partially sets a new state

**Parameters:**

| Name | Type | Default value | Description |
| ------ | ------ | ------ | ------ |
| s | `Partial`<`S`> | - |  new state data |
| `Default value` remember | `boolean` | false |  remember previous state using \`redoundo.Hist\` or not? |

**Returns:** `void`

___

