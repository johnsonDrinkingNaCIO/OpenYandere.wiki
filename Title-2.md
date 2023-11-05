# GamePlay

* [Managers](https://github.com/johnsonDrinkingNaCIO/OpenYandere/wiki/Title-2#managers)
* Characters

# Managers
They is only one Managers per class( just like irl), They are inherit from the generic class Singleton

any script can easily access them via calling the instance variable of the manager class

inherit the singleton to add extra functionality

etc: UImanager.Instance().openUI();

# Characters
Character class is the base class of all Characters(etc:students or senpai)

they consist important data 

# how interictal work
1. 
1. each npc has a gameobject that contains a prompt script(that is inherhit from a monoscript,called the interactables)1. 1. 
2. it checks if player is in range and calls the  Ui manager via the getRadialpromt
3. UI manager gives one copy of the radicalpromt Gameobject and activates it
4. the radicalpromt gameobject checks if the player held the key and invokes its on prompt trigger event
5. finally the prompt scipt which started this whole thing will deal with the invoked event
(etc: set up dialog box)
