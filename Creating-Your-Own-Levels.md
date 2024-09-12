> [!NOTE]
> If you find an issue with this page, or have a question about it, create an issue on this github repo with the appropriate label
> and a specific and understandable explanation so i can fix / answer it quickly.

As the mod is not getting a lot of updates, i thought i would make a doc page on how you can make your own levels that might even make it into the base mod.

# 1. How to Contribute

> [!NOTE]
> If you want a higher chance of your level to be implemented you should orientate it around [my map](https://docs.google.com/drawings/d/1vRQNlYqgyjRRzYt_Hpcydq1Q4GnssEjrsyT9kQ6mAnU/edit) and the backrooms wikidot
> 
> Sub-levels or side levels that don't interfere with the main path to the front rooms are also fine even if they do not appear on the map.

I would NOT recommend doing this without experience with unity and coding in C#.
I would recommend to view my code while doing it to see how I do it, even if it is terrible.

If you want your level to be included in the base mod you would have to create a fork on github so you can create a pull request for me to add it. If you don't want this you can just download the project and use it as that.

# 2. Creating a Scene

The Scene's name has to be the following: "Level [Level Number]". Any other way will not work.

## 2.1 Scene Setup

In your scene you will need the following:

- A `ModManager` component
  - This should already be available as a prefab
- A `NetworkingManager` component
  - This should also be a prefab
  - If it requires generation also add a Mod Network Manager component to it, to register all prefabs to generate
- A `GenerationManager`
  - Skip to [section 2.2](https://github.com/lstwo/wobblyrooms/wiki/_new#22-generation-manager) for further info
- A `GameMode` component
  - This has to be the custom `GameMode` script
  - Again is already a prefab
  - There assign your Networking Manager and Generation Manager

## 2.2 Generation Manager

The generation manager is optional but makes the level be able to infinitely and / or procedurally generate.

You can use premade ones, create your own versions of premade ones, or create it from scratch.

> [!NOTE]
> If there is a chance of soft locks with your manager (`MainGenerationManager`, or your custom one) you should add a UI Canvas to your scene
> and add as child the `The Text` prefab (ignore the name)

### 2.2.1 Premade Managers

The mod already has some premade managers. The values you can set should all have a tooltip, so you know what they do. If you still don't you can check out the code.

***

First one is the [`MainGenerationManager`](https://github.com/lstwo/wobblyrooms/blob/main/Assets/Backrooms%20Mod/Scripts/MainGenerationManager.cs). It's the one that's used by level 0, so if you want a similar thing to level 0, 3, 5, 6, or 7, use this one.

This one also has a version with entities called [`MainGenWithAgents`](https://github.com/lstwo/wobblyrooms/blob/main/Assets/Backrooms%20Mod/Scripts/MainGenWithAgents.cs) you should use if you want it to spawn [`NavMeshAgents`](https://docs.unity3d.com/2020.3/Documentation/Manual/class-NavMeshAgent.html) around the map.

***

Another manager is the [`HallwayGenManager`](https://github.com/lstwo/wobblyrooms/blob/main/Assets/Backrooms%20Mod/Scripts/HallwayGenManager.cs) which is used by level 2 and 4.

### 2.2.2 Custom Managers

If they don't fit your needs you can make your own by extending the [`BaseGenerationManager`](https://github.com/lstwo/wobblyrooms/blob/main/Assets/Backrooms%20Mod/Scripts/BaseGenerationManager.cs) class.

> [!IMPORTANT]
> To make sure all players have the same map, **ALWAYS** follow the following rules:
> 1. Make generation code server side with:
> ```c#
> if (!ModNetworkManager.Instance.IsServer()) yield break;
> ```
> 2. Generate all pieces with:
> ```c#
> ModNetworkManager.Instance.InstantiateNetworkPrefab();
> ```
> (Reference can be found [here](https://rubberbandgames.com/wobblylife/modsdkdocs/networkspawningprefabspage.html) and [here](https://rubberbandgames.com/wobblylife/modsdkdocs/class_mod_wobbly_life_1_1_network_1_1_mod_network_manager.html#a1560ab2d81f8fc6c64961cb00adb3912))

It has four methods, which each return `IEnumerators` (except for `EndGen`):

- **`AwakeGen`**
  - Cannot guarantee that everything has been initialized yet
  - Use this to initialize your own class
- **`StartGen`**
  - This is when most things should have been initialized
  - Should be used for pre-generation, if your map isnt dynamic / infinite
- **`UpdateGen`**
  - This should be used for infinite generation
  - Should be handled carefully
  - Has a list of player controllers as parameter
  - Is called every frame
- **`EndGen`**
  - Called before a new level gets loaded
  - Only one which isnt a coroutine

This should be all for the scene.

# 3. Implementing the level

Now that you have a level you can implement it by adding it to exits in the other levels and adding exits to your level.

## 3.1 Exits

Exits use the following components:

- `LevelSwitcher`
  - Allows the player to interact with it to switch levels
- `LevelSwitcherTrigger`
  - Teleports the player to the specified level on trigger entered

## 3.2 Main Menu

You can add it to the main menu for it to work with the save system.

> [!IMPORTANT]
> Only modify the prefab NOT the scene!

Under `MainMenuCanvas > Panel (1) > Game Settings` you can find the `AssignLists` component where you can add your level number and a sprite for the icon (optional)

# 4. Finished

Now that you got all this you should be done!

Once you're done you can test it and create a pull request once you are happy with it and i might accept it.