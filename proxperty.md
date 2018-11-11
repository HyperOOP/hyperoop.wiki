[timscada-core](../README.md) > ["proxperty"](./proxperty.md)

# External module: "proxperty"

## Index

### Functions

* [make](./proxperty.md#make)
* [makeH](./proxperty.md#makeh)

---

## Functions

<a id="make"></a>

###  make

▸ **make**<`T`>(target: *`T`*, after: *`function`*): `T`

*Defined in [proxperty.ts:10](https://github.com/algebraic-brain/hyperoop/blob/70d54cf/src/proxperty.ts#L10)*

Creates Proxy that calls `after` callback after set or delete entries of a `target`.

**Type parameters:**

#### T :  `any`
**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| target | `T` |  target object |
| after | `function` |  callback to execute after set or delete entries of \`target\` |

**Returns:** `T`

___
<a id="makeh"></a>

###  makeH

▸ **makeH**<`T`>(target: *`T`*, after: *`function`*, hist: *`Hist`*): `T`

*Defined in [proxperty.ts:37](https://github.com/algebraic-brain/hyperoop/blob/70d54cf/src/proxperty.ts#L37)*

Creates Proxy that calls `after` callback after set or delete entries of a `target`. Set or delete actions can be (re, un)done using `redoundo.Hist` argument.

**Type parameters:**

#### T :  `any`
**Parameters:**

| Name | Type | Description |
| ------ | ------ | ------ |
| target | `T` |  target object |
| after | `function` |  callback to execute after set or delete entries of \`target\` |
| hist | `Hist` |  \`redoundo.Hist\` object |

**Returns:** `T`

___

