# Tables

## class_guides

| Column | Type | Description |
|--------|------|-------------|
| id | int | ID Unique |
| name | varchar(255) | name of the class |
| title | varchar(255) | name of the guide |
| branch | varchar(255) | name of the branch class |
| difficulty | int | Percentage of class difficulty |
| tutorial | varchar(255) | URL YouTube Video | 

## equipment_class

| Column | Type | Description |
|--------|------|-------------|
| id | int | ID Unique |
| id_reference | int | ID of the guide |
| name | varchar(255) | name of the item |
| slot | int | ID slot |
| quality | int | ID quality of the item |
| source_image | varchar(255) | URL image of the item |
| link | varchar(255) | URL of the item (cavern of the time) |

### Slots

| ID | Slot |
|----|------|
| 1 | Head |
| 2 | Shoulders |
| 3 | Back|
| 4 | Chest |
| 5 | Shirt |
| 6 | Tabard |
| 7 | Wrists |
| 8 | Hands |
| 9 | Waist |
| 10 | Legs |
| 11 | Feet |
| 12 | Ring 1 |
| 13 | Ring 2 |
| 14 | Trinket 1 |
| 15 | Trinket 2 |
| 16 | Main Hand |
| 17 | Off-Hand |
| 18 | Distance |

### Quality

| ID | Quality |
|----|---------|
| 0 | Grey (Very common) |
| 1 | White (Common) |
| 2 | Green (Uncommon) |
| 3 | Blue (Rare) |
| 4 | Purple (Epic) |
| 5 | Gold (Very epic) |
| 6 | Orange (Legendary) |
