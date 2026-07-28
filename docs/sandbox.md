# Play EU4 as a historical sandbox

1. (Optional) Play with a mod

   The vanilla game is from 1444 to 1821. Mods can allow playing before or after this. Some examples:
   - [1180 BC](https://steamcommunity.com/sharedfiles/filedetails/?id=3018286115) (says it's abandoned but it still works)
   - [Extended Timeline](https://steamcommunity.com/sharedfiles/filedetails/?id=217416366)
     - 2 CE - modern times
   - [Imperium Universalis](https://steamcommunity.com/sharedfiles/filedetails/?id=679204773)
     - Roman Empire (612 BCE+)

1. Start the game, pick a starting point, and starting civilisation

1. Apply some cheats
   - Give yourself gold

     ```
     cash
     ```

   - Give yourself power points

     ```
     powerpoints
     ```

     ⓘ This gives 1000 points of administrative, diplomatic, and military power. To see these, click on the crest in the top left and click the first tab (Court). The bottom of the panel shows power points. See here for what it's used for: https://eu4.paradoxwikis.com/Monarch_power

   - Add manpower

     ```
     manpower
     ```

1. Get the country code
   1. Enable debug mode in the console

      ```
      debug_mode
      ```

   1. Hover over the country. On the line after _#Island_ you should see something like this:

      _# 1002 A28_

      In this example, the country code is _A28_

1. Let the AI play for a bit
   1. Switch to observe mode

      ```
      observe
      ```

   1. Unpause the game and let it play for a few days

   1. Pause the game

   1. Switch to player control using the country code, e.g.

      ```
      tag A28
      ```

#### Colonise

To colonise uncolonised land:

1. Look at top of screen to see if you have any colonists
   - There are 4 people icons (envoys) just left of top centre; colonist is one of them

1. If needed, give yourself a colonist, e.g.

   ```
   add_colonist A28
   ```

1. Click the uncolonised province > _Send_

   ⓘ The game only allows a limited number of colonists (e.g. 2), so it may say there are no colonists available

#### Send missionary

1. Give yourself a missionary, e.g.

   ```
   add_missionary A28
   ```

1. Open Production Interface (b) > _Send Missionary_

1. Click button by the province you wish to send to

#### Stability

If there's instability:

1. Give yourself monarch power points

   ```
   powerpoints
   ```

1. Click the shield icon in the top left and go to the _Stability and Expansion_ tab

1. _Handle them_ > _Boost stability_

#### Conquering territory

1. Click on a province > _Diplomacy_ > Build Spy Network\_

1. Once the spy network is built, _Diplomacy_ > _Fabricate Claim_

1. TODO
