## Table of Contents

### ItemPiles.API.openItemPile(target)
*(async)*

Visually opens a pile if it is enabled and a container (does not open a UI)

| Param    | Type                                   | Description         |
|----------|----------------------------------------|---------------------|
| target   | <code>Actor,Token,TokenDocument</code> | Target pile to open |

### ItemPiles.API.closeItemPile(target)
*(async)*

Visually closes a pile if it is enabled and a container (does not close a UI)

| Param    | Type                                   | Description          |
|----------|----------------------------------------|----------------------|
| target   | <code>Actor,Token,TokenDocument</code> | Target pile to close |

### ItemPiles.API.toggleItemPileClosed(target)
*(async)*

Visually toggles a pile's closed state if it is enabled and a container (does not show a UI)

| Param    | Type                                   | Description          |
|----------|----------------------------------------|----------------------|
| target   | <code>Actor,Token,TokenDocument</code> | Target open or close |

### ItemPiles.API.lockItemPile(target)
*(async)*

Opens a pile if it is enabled and a container

| Param    | Type                                   | Description         |
|----------|----------------------------------------|---------------------|
| target   | <code>Actor,Token,TokenDocument</code> | Target pile to lock |

### ItemPiles.API.unlockItemPile(target)
*(async)*

Closes a pile if it is enabled and a container

| Param    | Type                                   | Description           |
|----------|----------------------------------------|-----------------------|
| target   | <code>Actor,Token,TokenDocument</code> | Target pile to unlock |

### ItemPiles.API.isItemPileLocked(target)
*(async)*

Whether an item pile is locked. If it is not enabled or not a container, it is always false.

| Param    | Type                                   | Description          |
|----------|----------------------------------------|----------------------|
| target   | <code>Actor,Token,TokenDocument</code> | Target pile to check |

### ItemPiles.API.toggleItemPileLocked(target)
*(async)*

Whether an item pile is closed. If it is not enabled or not a container, it is always false.

| Param    | Type                                   | Description     |
|----------|----------------------------------------|-----------------|
| target   | <code>Actor,Token,TokenDocument</code> | Target to check |

### ItemPiles.API.isItemPileContainer(target)
*(async)*

Whether an item pile is a container. If it is not enabled, it is always false.

| Param    | Type                                   | Description     |
|----------|----------------------------------------|-----------------|
| target   | <code>Actor,Token,TokenDocument</code> | Target to check |

### ItemPiles.API.updateItemPile(target, newData)
*(async)*

Updates a pile with new data.

| Param   | Type                                   | Description                                               |
|---------|----------------------------------------|-----------------------------------------------------------|
| target  | <code>Actor,Token,TokenDocument</code> | Target pile to update                                     |
| newData | <code>object</code>                    | The target flags to update. Essentially acts as setFlags. |

### ItemPiles.API.transferItem(source, target, itemId, [quantity=1], [force=false])
*(async)*

Transfers an item from a source to a target, removing it or subtracting a number of quantity from the first to the second one, deleting the item if its quantity reaches 0.

| Param    | Type                                   | Description                              |
|----------|----------------------------------------|------------------------------------------|
| source   | <code>Actor,Token,TokenDocument</code> | The source to transfer the item from     |
| target   | <code>Actor,Token,TokenDocument</code> | The target to transfer the item to       |
| itemId   | <code>string</code>                    | The ID of the item to transfer           |
| quantity | <code>number</code>                    | How many of the item to transfer         |
| force    | <code>boolean</code>                   | Whether to ignore item type restrictions |


### ItemPiles.API.removeItem(target, itemId, [quantity=1], [force=false])
*(async)*

Subtracts the quantity of an item on an actor. If its quantity reaches 0, the item is removed from the actor.

| Param    | Type                                   | Description                              |
|----------|----------------------------------------|------------------------------------------|
| target   | <code>Actor,Token,TokenDocument</code> | The target to remove the item from       |
| itemId   | <code>string</code>                    | The ID of the item to remove             |
| quantity | <code>number</code>                    | How many of the item to remove           |
| force    | <code>boolean</code>                   | Whether to ignore item type restrictions |


### ItemPiles.API.addItem(target, itemId, [quantity=1], [force=false])
*(async)*

Adds an item to an actor.

| Param    | Type                                   | Description                              |
|----------|----------------------------------------|------------------------------------------|
| target   | <code>Actor,Token,TokenDocument</code> | The target to add the item from          |
| itemData | <code>object</code>                    | The item's data to add to this target    |
| quantity | <code>number</code>                    | How many of the item to add              |
| force    | <code>boolean</code>                   | Whether to ignore item type restrictions |


### ItemPiles.API.transferAllItems(source, target, [itemTypeFilters=false])
*(async)*

Transfers all items between the source and the target.

| Param           | Type                                   | Description                                                               |
|-----------------|----------------------------------------|---------------------------------------------------------------------------|
| source          | <code>Actor,Token,TokenDocument</code> | The source to transfer all items from                                     |
| target          | <code>Actor,Token,TokenDocument</code> | The target to transfer all items to                                       |
| itemTypeFilters | <code>array,boolean</code>             | Item types to filter as an array. If false, default filters will be used. |


### ItemPiles.API.createPile(position, [pileName])
*(async)*

Creates the default item pile at a location. If provided an actor's name, an item pile will be created of that actor, if it is a valid item pile.

| Param    | Type                | Description                                     |
|----------|---------------------|-------------------------------------------------|
| position | <code>object</code> | The position to create an empty item pile at    |
| pileName | <code>string</code> | (OPTIONAL) The name of the pile actor to create |


### ItemPiles.API.turnTokenIntoItemPile(target, [pileSettings={}], [tokenSettings={}])
*(async)*

Adds an item to an actor.

| Param         | Type                                   | Description                                |
|---------------|----------------------------------------|--------------------------------------------|
| target        | <code>Actor,Token,TokenDocument</code> | The target to turn into an item pile       |
| pileSettings  | <code>object</code>                    | Optional overrides of the pile's settings  |
| tokenSettings | <code>object</code>                    | Optional overrides of the token's settings |


### ItemPiles.API.revertTokenFromItemPile(target, [tokenSettings={}])
*(async)*

Adds an item to an actor.

| Param         | Type                                   | Description                                |
|---------------|----------------------------------------|--------------------------------------------|
| target        | <code>Actor,Token,TokenDocument</code> | The target to revert from an item pile     |
| tokenSettings | <code>object</code>                    | Optional overrides of the token's settings |


### ItemPiles.API.setCurrencyAttribute(inCurrencies)
*(async)*

Sets the attributes used to track each currency in this system

| Param        | Type                      | Description                                     |
|--------------|---------------------------|-------------------------------------------------|
| inCurrencies | <code>string,array</code> | The attributes to use as currencies from actors |

### ItemPiles.API.setItemQuantityAttribute(inAttribute)
*(async)*

Sets the inAttribute used to track the quantity of items in this system

| Param       | Type                  | Description                                   |
|-------------|-----------------------|-----------------------------------------------|
| inAttribute | <code>string</code>   | The attribute to use to track item quantities |

### ItemPiles.API.setItemTypeAttribute(inAttribute)
*(async)*

Sets the attribute used to track the item type in this system

| Param       | Type                  | Description                             |
|-------------|-----------------------|-----------------------------------------|
| inAttribute | <code>string</code>   | The attribute to use to track item type |

### ItemPiles.API.setItemTypeFilters(inFilters)
*(async)*

Sets the filters for item types eligible for interaction within this system

| Param     | Type                      | Description                                    |
|-----------|---------------------------|------------------------------------------------|
| inFilters | <code>string,array</code> | The item type filters eligible for interaction |