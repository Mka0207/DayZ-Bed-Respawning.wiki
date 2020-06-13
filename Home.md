![](https://steamuserimages-a.akamaihd.net/ugc/1173698544688557744/82BA08CB0B4B0038CA33F331D6A21C612AEA9971/)

# Currently Supported Mods :
Sleeping Bags from MunghardsItempack.

Bed Kit from Base_Storage.

Bed Kit from BaseBuildingPlus.

Sleeping Bags from OP_BaseItems.

## ATTENTION EXPANSION MOD USERS!
You must complete this step before proceeding to make sure this mod works.
Please go to your expansion mission file located here :

`mpmissions/Expansion.ChernarusPlus/init.c`

Then update your StartingEquipSetup function to add lines 61-63 in the example here :
https://github.com/Mka0207/DayZ-Bed-Respawning/blob/master/Example_Mission_File/expansion/init.c

## Step #1
Go to your root DayZ folder and locate the "!Workshop folder", open it and find the "@Bed-Respawning" folder.
Open the folder and copy the "BedRespawn" folder into your servers "profile" folder. After that, copy the key file from the "Keys" folder and paste it into your servers root "keys" folder.

## Step #2
Now if all things were done correctly, simply mount the mod and restart the server then you should be good to go!

## How to use :
After placing a bed or bag from the supported mods, the position will be saved so you spawn there after death.
Placing a bed kit after you already have one will just overwrite the previous bed respawn location.
If the bed is deconstructed then you cannot spawn there. Beds are loaded/saved from a text file.

Positions / Guids / Config of placed beds are stored in the servers profile folder under the directory name "BedRespawn".

BedDataConfig.txt can be edited to turn certain items on or off as respawn capable items, meaning you don't have to allow "Single Bed Kit" as a spawning location if you don't want. Just be sure to set both named classes to zero!