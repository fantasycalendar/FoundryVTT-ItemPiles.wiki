## Table of Contents



### preCreateItemPile

A hook event that fires before an item pile has been created.

| Param     | Type                   | Description                                                                                |
|-----------|------------------------|--------------------------------------------------------------------------------------------|
| tokenData | <code>TokenData</code> | The token data that is about to be created, which contains the item pile data in the flags |

### closeItemPile

A hook event that fires after an item pile has been closed.

| Param     | Type                       | Description                        |
|-----------|----------------------------|------------------------------------|
| token     | <code>TokenDocument</code> | The token document that was closed |


### openItemPile

A hook event that fires after an item pile has been opened.

| Param     | Type                       | Description                        |
|-----------|----------------------------|------------------------------------|
| token     | <code>TokenDocument</code> | The token document that was opened |

### lockItemPile

A hook event that fires after an item pile has been locked.

| Param     | Type                       | Description                        |
|-----------|----------------------------|------------------------------------|
| token     | <code>TokenDocument</code> | The token document that was locked |

### unlockItemPile

A hook event that fires after an item pile has been unlocked.

| Param     | Type                       | Description                          |
|-----------|----------------------------|--------------------------------------|
| token     | <code>TokenDocument</code> | The token document that was unlocked |

### createItemPile

A hook event that fires after an item pile has been created.

| Param     | Type                       | Description                         |
|-----------|----------------------------|-------------------------------------|
| token     | <code>TokenDocument</code> | The token document that was created |
| flagData  | <code>object</code>        | The configuration of the item pile  |


### preUpdateItemPile

A hook event that fires before an item pile is going to be updated

| Param    | Type                       | Description                                              |
|----------|----------------------------|----------------------------------------------------------|
| token    | <code>TokenDocument</code> | The token document that is going to be updated           |
| newData  | <code>object</code>        | The new configuration of the item pile                   |
| diffData | <code>object</code>        | The difference between the old and the new configuration |


### updateItemPile

A hook event that fires after an item pile has been updated

| Param     | Type                        | Description                                              |
|-----------|-----------------------------|----------------------------------------------------------|
| token     | <code>TokenDocument</code>  | The token document that is going to be updated           |
| diffData  | <code>object</code>         | The difference between the old and the new configuration |

### preDeleteItemPile

A hook event that fires before an item pile is going to be deleted

| Param     | Type                        | Description                                    |
|-----------|-----------------------------|------------------------------------------------|
| token     | <code>TokenDocument</code>  | The token document that is going to be deleted |

### deleteItemPile

A hook event that fires after an item pile has been deleted

| Param     | Type                        | Description                              |
|-----------|-----------------------------|------------------------------------------|
| token     | <code>TokenDocument</code>  | The token document that has been deleted |