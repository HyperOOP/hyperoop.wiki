[timscada-core](../README.md) > ["hyperoop"](../modules/_hyperoop_.md)

# External module: "hyperoop"

## Index

### Classes

* [Actions](../classes/_hyperoop_.actions.md)
* [SubActions](../classes/_hyperoop_.subactions.md)

### Interfaces

* [ActionsParentI](../interfaces/_hyperoop_.actionsparenti.md)

### Type aliases

* [Renderer](_hyperoop_.md#renderer)
* [Spin](_hyperoop_.md#spin)
* [VNode](_hyperoop_.md#vnode)
* [View](_hyperoop_.md#view)

### Variables

* [h](_hyperoop_.md#h)

### Functions

* [init](_hyperoop_.md#init)
* [view](_hyperoop_.md#view-1)

### Object literals

* [renderer](_hyperoop_.md#renderer-1)

---

## Type aliases

<a id="renderer"></a>

###  Renderer

**Ƭ Renderer**: *`object`*

*Defined in [hyperoop.ts:11](https://github.com/algebraic-brain/hyperoop/blob/70d54cf/src/hyperoop.ts#L11)*

Type of renderer that should be called for page re-rendering.

#### Type declaration

 render: `function`

▸(): `function`

**Returns:** `function`

___
<a id="spin"></a>

###  Spin

**Ƭ Spin**: *`object`*

*Defined in [hyperoop.ts:6](https://github.com/algebraic-brain/hyperoop/blob/70d54cf/src/hyperoop.ts#L6)*

#### Type declaration

 Value: `boolean`

___
<a id="vnode"></a>

###  VNode

**Ƭ VNode**: *`VNode`<`A`>*

*Defined in [hyperoop.ts:19](https://github.com/algebraic-brain/hyperoop/blob/70d54cf/src/hyperoop.ts#L19)*

VDOM representation of an `Element`.

___
<a id="view"></a>

###  View

**Ƭ View**: *`View`<[Spin](_hyperoop_.md#spin), [Renderer](_hyperoop_.md#renderer)>*

*Defined in [hyperoop.ts:22](https://github.com/algebraic-brain/hyperoop/blob/70d54cf/src/hyperoop.ts#L22)*

The view function describes the application UI as a tree of VNodes.

___

## Variables

<a id="h"></a>

### `<Let>` h

**● h**: *`h`* =  hyperapp.h

*Defined in [hyperoop.ts:16](https://github.com/algebraic-brain/hyperoop/blob/70d54cf/src/hyperoop.ts#L16)*

JSX factory function, creates `VNode`s

___

## Functions

<a id="init"></a>

###  init

▸ **init**(el: *`HTMLElement`*, view: *`View`*): `void`

*Defined in [hyperoop.ts:43](https://github.com/algebraic-brain/hyperoop/blob/70d54cf/src/hyperoop.ts#L43)*

initialize DOM element with a hyperoop `View`

**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| el | `HTMLElement` |  \- |
| view | `View` |   |

**Returns:** `void`

___
<a id="view-1"></a>

###  view

▸ **view**<`S`,`A`>(a: *`A`*, v: *`function`*): `View`

*Defined in [hyperoop.ts:29](https://github.com/algebraic-brain/hyperoop/blob/70d54cf/src/hyperoop.ts#L29)*

Creates `View` object

**Type parameters:**

#### S :  `any`
#### A :  [Actions](../classes/_hyperoop_.actions.md)<`S`>
**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| a | `A` |  \`Actions\` object |
| v | `function` |  function that returns a VDOM tree |

**Returns:** `View`

___

## Object literals

<a id="renderer-1"></a>

### `<Let>` renderer

**renderer**: *`object`*

*Defined in [hyperoop.ts:36](https://github.com/algebraic-brain/hyperoop/blob/70d54cf/src/hyperoop.ts#L36)*

<a id="renderer-1.render-1"></a>

####  render

▸ **render**(): `(Anonymous function)`

*Defined in [hyperoop.ts:36](https://github.com/algebraic-brain/hyperoop/blob/70d54cf/src/hyperoop.ts#L36)*

**Returns:** `(Anonymous function)`

___

___

