# Features

1. [Character](#character-creation)
1. [Inventory](#inventory)
1. [Equipament](#equipament)
1. [Leveling](#leveling)
1. [Battle](#battle)


# Character

## Creating hero

```js
const gg = new GenericGame()

const hero = gg.class.Character({
  name: 'Generic hero'
})
```


# Inventory


## Carry/Drop

```js
const gg = new GenericGame()

const hero = gg.class.Character({
  name: 'Generic hero'
})

const greatSword = new gg.class.Weapon({
  name: 'Great sword',
  type: gg.const.item.EQUIPABLE,
  slotType: {name: 'handheld'},
  attacks: [
    new gg.class.Attack({damage: 10, delay: 100})
  ]
})

// Carry
hero.inventory.carry(greatSword).then(() => {
  // hero.inventory.items.length === 1
  // hero.inventory.items[0].name === 'Great sword'
})

//Drop
hero.inventory.drop(greatSword).then(() => {
 // hero.inventory.items.length === 0
})
```


# Equipament

```js
const gg = new GenericGame()

const hero = gg.class.Character({
  name: 'Generic hero'
})

const greatSword = new gg.class.Weapon({
  name: 'Great sword',
  type: gg.const.item.EQUIPABLE,
  slotType: {name: 'handheld'},
  attacks: [
    new gg.class.Attack({damage: 10, delay: 100})
  ]
})
const armet = new gg.class.Vest({
  name: 'Armet',
  slotType: {name: 'helmet'},
  type: gg.const.item.EQUIPABLE,
  effects: [
    new gg.class.Characteristic({name: gg.const.characteristic.DEFENSE, value: 1})
  ]
})

hero.equipament.addSlot({type: 'handheld'})
hero.equipament.equip(sword).then((equiped) => {
  // equiped.name === 'Great sword'
})

hero.equipament.addSlot({type: 'helmet'})
hero.equipament.equip(armet).then(() => {
  // hero.equipament.getModifiers()[1].value === 1
})

```


# Leveling

## Gaining experience and leveling


```js
const gg = new GenericGame()

const hero = gg.class.Character({
  name: 'Generic hero'
})

// hero.getLevel() === 0
return hero.experience.gain(10).then(success => {
  // hero.getLevel() === 1
})
```



# Battle

## Single attack

```js
const gg = new GenericGame()
const hero = new gg.class.Character({name: 'Generic hero'})
const villain = new gg.class.Character({name: 'Generic villain'})

hero.battle.attack(villian).then(() => {
  const status = villian.status.get()
  // status.life - status.damageTaken === 90
})
```

## Fight until death

```js
const gg = new GenericGame()
const hero = new gg.class.Character({name: 'Generic hero'})
const villain = new gg.class.Character({name: 'Generic villain'})
const greatSword = new gg.class.Weapon({
  name: 'Great sword',
  type: gg.const.item.EQUIPABLE,
  slotType: {name: 'handheld'},
  attacks: [
    new gg.class.Attack({damage: 10, delay: 100})
  ]
})

hero.equipament.addSlot({type: 'handheld'})
hero.equipament.equip(greatSword)

return hero.battle.conflict(villian).then(() => {
  // villian.battle.isAlive() === false
})
```


## Battle events

```js
const gg = new GenericGame()
const hero = new gg.class.Character({name: 'Generic hero'})
const villain = new gg.class.Character({name: 'Generic villain'})

villian.events.on('battle:[before]attack', ({ attack }) => {})
villian.events.on('battle:[after]attack', ({ attack }) => {})
villian.events.on('battle:[before]defend', ({ attack }) => {})
villian.events.on('battle:[after]defend', ({ attack }) => {})
villian.events.on('battle:[before]takingDamage', ({ status }) => {})
villian.events.on('battle:[after]takingDamage', ({ status }) => {})

return hero.battle.attack(villian).then(() => {
  return villian.battle.attack(hero)
})
```
