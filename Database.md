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
| 2 | Neck |
| 3 | Shoulders |
| 4 | Back|
| 5 | Chest |
| 6 | Shirt |
| 7 | Tabard |
| 8 | Wrists |
| 9 | Hands |
| 10 | Waist |
| 11 | Legs |
| 12 | Feet |
| 13 | Ring 1 |
| 14 | Ring 2 |
| 15 | Trinket 1 |
| 16 | Trinket 2 |
| 17 | Main Hand |
| 18 | Off-Hand |
| 19 | Distance |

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

## gems_class

| Column | Type | Description |
|--------|------|-------------|
| id | int | ID unique |
| id_reference | int | ID of the guide |
| name | varchar(255) | gem name |
| slot_gem | int | ID gem slot |
| quality | int | ID quality of the item |
| source_image | varchar(255) | URL image of the item |
| link | varchar(255) | URL of the item (cavern of the time) |

### slot_gem

| ID | Slot |
|----|------|
| 1 | Meta |
| 2 | Red |
| 3 | Yellow |
| 4 | Blue |
| 5 | Orange |
| 6 | Green |
| 7 | Purple |
| 8 | Prisma |

## glyphs_class

| Column | Type | Description |
|--------|------|-------------|
| id | int | ID unique |
| id_reference | int | ID of the guide |
| name | varchar(255) | glyph name |
| priority | int | ID glyph priority |
| quality | int | ID quality of the item |
| description_use | varchar(1000) | When is use it? |
| source_image | varchar(255) | URL image of the item |
| link | varchar(255) | URL of the item (cavern of the time) |

### priority

| ID | Type |
|----|------|
| 1 | Prime |
| 2 | Major |
| 3 | Minor |