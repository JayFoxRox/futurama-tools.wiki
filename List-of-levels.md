## Level transitions

The order of the levels is a bit weird in Futurama. But this is it:

```
$ grep \"Level -R ./ -A 1 | grep ChangeLevel -B1 # + some post-processing
./level1-1.rb:PUSH string "Level1-2"
./level1-2.rb:PUSH string "Level1-3"
./level1-3.rb:PUSH string "Level1-4"
./level1-4.rb:PUSH string "Level1-5"
./level1-5.rb:PUSH string "Level1-7"
./level1-7.rb:PUSH string "Level1-6"
./level1-6.rb:PUSH string "Level2-1"
./level2-1.rb:PUSH string "Level2-6"
./level2-6.rb:PUSH string "Level2-2"
./level2-2.rb:PUSH string "Level2-3"
./level2-3.rb:PUSH string "Level2-4"
./level2-4.rb:PUSH string "Level2-5"
./level2-5.rb:PUSH string "Level3-1"
./level3-1.rb:PUSH string "Level3-2"
./level3-2.rb:PUSH string "Level3-3"
./level3-5.rb:PUSH string "Level3-3" # Skipped because 3-2 jumps to 3-3
./level3-3.rb:PUSH string "Level3-6"
./level3-6.rb:PUSH string "Level3-4"
./level3-4.rb:PUSH string "Level4-1"
./level4-1.rb:PUSH string "Level5-1"
./level5-1.rb:PUSH string "Level5-2"
./level5-2.rb:PUSH string "Level5-3"
./level5-3.rb:PUSH string "Level1-1"
```

*Note: level3-5 is skipped! See https://tcrf.net/Futurama#Courtyard_Level*

## Level files

These files represent the following levels:

* Level1: Fry
    * Level1-1: 'Planet Express'
    * Level1-2: Sewers
    * Level1-3: Subway
    * Level1-4: Old New York
    * Level1-5: Red Light District
    * Level1-7: Uptown
    * Level1-6: New New York
* Level2: Bender
    * Level2-1: Weasel Canyon
    * Level2-6: 'Run, Bender, Run'
    * Level2-2: The Mine Facility
    * Level2-3: Red Rock Creek
    * Level2-4: The Junkyard
    * Level2-5: Rumble in the Junkyard
* Level3: Leela
    * Level3-1: Market Square
    * Level3-2: Left Wing
    * Level3-5: 'Courtyard II (removed)'
    * Level3-3: Right Wing
    * Level3-6: 'Temple Courtyard'
    * Level3-4: Inner Temple
* Level4: Zoidberg
    * Level4-1: Bogad Swamp Trail
* Level5: Mom
    * Level5-1: Bender's Breakout (Bender)
    * Level5-2: 'Leela's Last Laugh'
    * Level5-3: Fry Fights Back (Fry)
* level7: *Unknown*
    * level7-1: 'Artist Test Level'

*Note: level7 is not included, but is mentioned in levelnames.ldb*
