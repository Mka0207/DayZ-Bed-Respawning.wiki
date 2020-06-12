![](https://steamuserimages-a.akamaihd.net/ugc/1173698544688557744/82BA08CB0B4B0038CA33F331D6A21C612AEA9971/)

# Currently Supported Mods :
Sleeping Bags from MunghardsItempack.
Bed Kit from Base_Storage.
Bed Kit from BaseBuildingPlus.
Sleeping Bags from OP_BaseItems.

# How to install :

## Step #1
First you must edit the mission file, depending on what mission you are running you will need to edit it differently:

### Expansion users :
mpmissions\Expansion.ChernarusPlus\init.c

### Normal Chernarus users :
mpmissions\dayzOffline.chernarusplus\init.c

### Livonia users :
mpmissions\dayzOffline.enoch\init.c

Open the init.c file and locate the **StartingEquipSetup** function, place the code at the bottom :
`PlayerIdentity id = player.GetIdentity();
BedFrameWork.FixSpawningHeight( player, BedFrameWork.AttemptBedSpawn( id,player.GetPosition() ) );
BedFrameWork.BreakOldSpawnBed( id, BedFrameWork.AttemptBedSpawn( id,player.GetPosition() ) );`

The **StartingEquipSetup** function should look like this when your all done :

https://pastebin.com/raw/SwJhb9J7 : Expansion
https://pastebin.com/raw/erKMHjrv : Chernarus Plus

Note : If you **DONT** want limited beds spawns, just comment out or remove this line :
`BedFrameWork.BreakOldSpawnBed( id, BedFrameWork.AttemptBedSpawn( id,player.GetPosition() ) );`

## Step #2
Go to your root DayZ folder and locate the "!Workshop folder", open it and find the "@Bed-Respawning" folder.
Open the folder and copy the "BedRespawn" folder into your servers "profile" folder. After that, copy the key file from the "Keys" folder and paste it into your servers root "keys" folder.

## Step #3
Now if all things were done correctly, simply mount the mod and restart the server then you should be good to go!

## How to use :
After placing a bed or bag from the supported mods, the position will be saved so you spawn there after death.
Placing a bed kit after you already have one will just overwrite the previous bed respawn location.
If the bed is deconstructed then you cannot spawn there. Beds are loaded/saved from a text file.

Positions / Guids / Config of placed beds are stored in the servers profile folder under the directory name "BedRespawn".

BedDataConfig.txt can be edited to turn certain items on or off as respawn capable items, meaning you don't have to allow "Single Bed Kit" as a spawning location if you don't want. Just be sure to set both named classes to zero!