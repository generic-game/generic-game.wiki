# Contents

1. [Character](#character-related-classes)
1. [Shop](#shop-related-classes)
1. [Item](#item-related-classes)
1. Map _**#TODO**_


# Classes

## Character related classes

List of classes that compose Character class

### Character

The class  is used to any character (hero, mob, villain, boss) in the game.

Attribute              | Default value                                | Description
---------------------- | -------------                                | ----------
name                   | [Name](#name) instance                       | Characters name and it's type (hero, mob, whatever type)
events                 | [EventEmmiter](#eventemmiter) instance       | NodeJS EventEmmiter instance                        
inventory              | [Inventory](#inventory) instance             | Character stored items
equipament             | [Equipament](#equipament) instance           | Character equipped items
characteristics        | [Characteristics](#characteristics) instance | Character characteristics
battle                 | [Battle](#battle) instance                   | Character battle behavior                        
status                 | [Status](#status) instance                   | Character computed status (equipment, characteristics)                        
wallet                 | [Wallet](#wallet) instance                   | Character money (any type of currency)                        



### Name

Attribute | Default value | Description
----------|---------------|--------------------------------------------
name      | ''            | Character name (E.x.: `Some custom name`)
type      | ''            | Character type (E.x.: `someType`)

### EventEmmiter

A [NodeJS Emmiter](https://nodejs.org/api/events.html)

### Inventory

Attribute | Default value | Description
----------|---------------|----------------------------------------
items     | []            | Inventory items, list of [Item](#item) instances
capacity  | 1             | Inventory capacity


### Equipament

Attribute | Default value | Description
----------|---------------|-------------------------------------------------
items     | []            | Equiped items, list of [Item](#item) instances
slots     | []            | Equipament slots, list of [Slot](#slot) instances

### Characteristics

Attribute | Default value | Description
----------|---------------|-------------------------------------------------
characteristics     | []            | List of [Characteristic](#characteristic) instances


### Battle

Attribute | Default value | Description
----------|---------------|----------------------------------
character | []            | Self instance, Character instance

#### Events

Name                          | Arguments
------------------------------|------------------------------
`battle:[before]attack`       | `[{attack: [Attack](#attack) instance}]`
`battle:[after]attack`        | `[{attack: [Attack](#attack) instance}]`
`battle:[before]defend`       | `[{attack: [Attack](#attack) instance}]`
`battle:[after]defend`        | `[{attack: [Attack](#attack) instance}]`
`battle:[before]takingDamage` | `[{status: { damage }}]`
`battle:[after]takingDamage`  | `[{status: { damage }}]`


### Status

Attribute | Default value | Description
----------|---------------|----------------------------------
character | []            | Self instance, Character instance


### Wallet

Attribute  | Default value | Description
-----------|---------------|----------------------------------------------------------------------
currencies | []            | List of currencies (character may have gold, diamonds, in-game money)



## General related classes


### Characteristic

Attribute | Default value | Description
----------|---------------|---------------------
name      | ''            | Characteristic name
value     | 0             | Characteristic value

### Item

Attribute | Default value | Description
----------|---------------|------------------------------------------------
name      | ''            | Item name
weight    | 1             | Item weight
type      | *required*    | Item type `item.EQUIPABLE` or `item.CONSUMABLE`
slotType  | *required*    | [SlotType](#slottype) instance


### Slot

Attribute | Default value | Description
----------|---------------|---------------
name      | ''            | Slot name

### SlotType

Attribute | Default value | Description
----------|---------------|---------------
name      | ''            | Slot type name


## Item related classes

### Weapon

class [Weapon](#weapon) extends [Item](#item)

Attribute   | Default value | Description
------------|---------------|------------------------------------------------
name        | ''            | Item name
weight      | 1             | Item weight
type        | *required*    | Item type `item.EQUIPABLE` or `item.CONSUMABLE`
slotType    | *required*    | [SlotType](#slottype) instance
attacks     | *required*    | [Attack](#attack) instance
floorDamage | 0             | Damage increment in every attack


#### Attack

Attribute | Default value | Description
----------|---------------|-------------------------------------------------------
damage    | 0             | Damage
delay     | 0             | Weapon delay
effects   | []            | Permanent effects to character with the weapon equiped


## Shop related classes

### Shop

Attribute | Default value | Description
----------|---------------|---------------
name      | ''            | Shop name
items     | []            | List of [Item](#item) instance