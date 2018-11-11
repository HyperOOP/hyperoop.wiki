[timscada-core](../README.md) > ["hyperoop"](./hyperoop.md)

# External module: "hyperoop"

## Index

### Classes

* [Actions](./hyperoop_actions.md)
* [SubActions](./subactions.md)

### Interfaces

* [ActionsParentI](./actionsparenti.md)

### Type aliases

* [Renderer](./hyperoop.md#renderer)
* [Spin](./hyperoop.md#spin)
* [VNode](./hyperoop.md#vnode)
* [View](./hyperoop.md#view)

### Variables

* [h](./hyperoop.md#h)

### Functions

* [init](./hyperoop.md#init)
* [view](./hyperoop.md#view-1)

### Object literals

* [renderer](./hyperoop.md#renderer-1)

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

**Ƭ View**: *`View`<[Spin](./hyperoop.md#spin), [Renderer](./hyperoop.md#renderer)>*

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
#### A :  [Actions](./hyperoop_actions.md)<`S`>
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

