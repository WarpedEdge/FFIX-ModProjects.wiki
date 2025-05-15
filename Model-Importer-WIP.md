# Document Purpose
As of Memoria v.2025.05.12 Model Importing is now introduced allowing custom Weapons, Models, etc. be added into the game.

Push Request (PR): https://github.com/Albeoris/Memoria/pull/991 outlines instructions on the feature. Please give it a read to understand capabilities and naming conventions.

This document will further demonstrate the process and provide useful tips to allow for ease of use.

## Pre-Requisites
* Blender
* Legit copy of the game
* Items with FBX format for importing (The game only supports currently FBX Binary and ASCII)
    *  If it is in a different format like XPS or any other, you will need to first convert it to FBX


## Weapon Importing

As stated in the PR weapons follow a specific naming format and path they need to be placed in for a MOD: 

`GEO_WEP_{Name} -> for playable weapon models (in subfolder "BattleMap/BattleModel/6/")`


## Model Importing (WIP)