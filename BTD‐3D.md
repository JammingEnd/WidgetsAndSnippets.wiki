# Wiki for the BTD-3D folder

# waves and path

##  waveSpawner
this is the Main section of a wavespawner. it takes WaveDefs that contain the info about the waves. 
in combination with the other required scripts, its an highly customizable system for waves of any kind. 

possible changes are:
replacing startPosition with an vector2 or vector3 and add a function that spawns it within the area. 

##  Wavedef
this Scriptableobject takes GroupingDef's. this basically a container inbetween the wavespawner and groups. this is done to you can have different types of Units/enemies whatever. individually fully customizable because all the params are defined in the group.

##  GroupingDef
this Scriptableobject takes the GameObject (prefab) of an unit, 
SpawnInterval: (seconds) spawns a unit after every X (in waveSpawner it runs until the spawnedUnits = Unitcoutn)
SpawnsAfter: (seconds) after how many seconds this group will start spawning)
UnitCount: how many Instances of this unit are spawned in total

## PathingDef
Uses a node based system to linearly go to the transform and switch to the next node once its in its vicinity. 

# upgrades

## UpgradePath
the Mono for the upgradePaths
contains a list of UpgradeSCdefs and the OnUpgradeFunction

## UpgradeSCDef
the scriptableObject portion of the upgrade scripts
The scripts makes uses of Wrappers (serializable classes that contain fields/properties). to pass statistics and other data to the main stat-logic part of the Unit

# Attacks

## AttackingDef
The Mono for the attacks. 
using UsedAttackDefs, it creates a Coroutine for every attack type it has in its list. this way, you can have a unit with a fast firing gun and a slow canon within the same script. 
in addition. it uses OnTriggerEnter for target Acquisition since its very cheap in computing power.

## UsedAttackDef
the base class for an attack. its virtually the same as the scriptableObject of an attack but with the addition function of the: \n
SetBaseStats(BaseAttackSCDef) - pass in the base attack scriptable to set the base stats of this object \n
Upgrade(Wrapper Enum, Wrapper Values) - using switch-cases, the upgrade method uses reflection to increase the stat based on the enum type and the associated value (increase) of it. \n

## BaseAttackSCDef
defines the base on an attack. 
can be customized. its about the flow :)

