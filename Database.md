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
| 1 | Shoulders |
| 1 | HEAD |
| 1 | HEAD |
| 1 | HEAD |
| 1 | HEAD |
| 1 | HEAD |
