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
| 5 | Wrists |
| 6 | Hands |
| 7 | Waist |
| 8 | Legs |
| 9 | Feet |
| 10 | Ring 1 |
| 11 | Ring 2 |
| 12 | Trinket 1 |
| 13 | Trinket 2 |
| 14 | Main Hand |
| 15 | Off-Hand |
| 16 | Other slot hand |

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
