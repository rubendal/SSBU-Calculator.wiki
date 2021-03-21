Making this for all characters requires a lot of effort since only part of the data is on scripts and hitboxes are still linked to game animations instead of moves which players usually refer them to so having some help is really appreciated

Character data is stored on individual Google Sheets documents which are read using it's API like if it were a relational database with each sheet as a table and organized to be stored on a single JSON file for the calculator (and any other app) can use

All character sheets can be found on this [folder](https://drive.google.com/drive/folders/1Z55Oko2ciXgW_A12vNioUH0nZWwBSfHs) however to be able to edit them you need to `Request edit access` to be able to modify them, this is done to make sure not everyone can edit them and reduce the amount of issues that could be caused. On the comments please indicate who you are when requesting it.

On the folder there is another folder named `(Patch version) csv data`, these contain hitboxes, grabs and throws data on a spreadsheet format so you can copy and paste it to the character sheet you want to work with in case I haven't put it there yet or to replace previous patch data

## Character sheet

### Name

This sheet only contains 3 fields

|    Field    | Description |
| ----------- | ----------- |
| Internal name      | Character internal codename used in game files       |
| English name       | Character English name        |
| Japanese name      | Character Japanese name (you can get it [from the wiki](https://www.ssbwiki.com/))       |

### Move Types

This sheet contains a table with 2 columns, **Move** and **Type**. This is done to classify moves, allow filtering and apply different functions depending on the type of move like shieldstun multipliers for aerials and smash attacks

### Moves

This sheet contains move names and data that applies to all the move like FAF, landing lag, autocancel windows and flags like: Is it a projectile? Is the projectile attached to the character? Is it an item?

Moves can be splitted into multiple parts by putting the same Move identifier (first column of Move Types sheet) but changing the move name, this is usually done to separate multiple hits or specific actions like landing hitboxes, command inputs, aerial versions or specific hits

Example: Ridley's Wing Blitz is a single move, but has multiple variations based on control stick input and has an additional landing hitbox for the downwards version so it should have the following move names

```
Wing Blitz (Forward)
Wing Blitz (Back)
Wing Blitz (Upwards)
Wing Blitz (Downwards)
Wing Blitz (Downwards, Landing)
```

### Hitboxes, Grabs and Throws

Hitbox, Grabboxes and Throw parameters are inserted here, the first column indicates the move name (from second column of Moves sheet) where it's used. Use the script and it's parameters to identify it.

Data in these sheets is from the csv files (copy-pasted starting cell B2), most of them are scraped directly from scripts, however values like start and end frame are calculated and could be wrong which can be edited manually

Note: End frame is the frame hitbox is cleared on script, not final active hitbox frame. Hitboxes with end frame = 0 means the hitbox isn't cleared after script ends (like projectiles), you can replace it with `final active hitbox frame + 1` 

### Counters/Reflectors

Moves that have counters or reflectors are added here, the second column `Counter?` holds a flag that indicates if it's a counter or not.

In the case of counters speed and lifetime multipliers fields are ignored

### Modifiers

Characters can have attribute modifiers like Monado Arts and Winged Mode, these apply multipliers to damage, KB, shields, walk/run/air speed and more, if they have it add a row with it's name and any multiplier they use, if they don't modify an attribute listed on the columns just set it to `1`