# Custom Processes

_Note: this tutorial assumes you are using KitchenLib, which is recommended for creating custom GDOs. However, the content is generally still applicable for non-KitchenLib mods. Also, because I assume you are using KitchenLib, I assume that you know that you need to register all CustomGDOs with `AddGameDataObject()` in your mod's `OnPostActivate`. Thus, I will not be explicitly telling you to do this within the tutorial._ 

## 1. What are processes?
In _PlateUp!_, **processes** define the methods to transform an item into another item. Some vanilla processes include "Cook", "Chop", "Knead", and "Clean" (note: processes are used for other things, such as the calling and research desks, but I assume you are here to learn about the item conversion processes).

Processes are defined to only be able to be performed on certain appliances. These appliances can apply multipliers to the duration of the item conversions (think hob vs danger hob) and can either be automatic or not (think workstation vs mixer).

There are three aspects of processes to understand:
* A **process** (PlateUp: `Process`, KitchenLib: `CustomProcess`) defines the common information about processes, such as the name, the icon, and which appliance is the "default" one for the process (e.g., counter for chop, hob for cook).
* An **appliance process** (PlateUp: `Appliance.ApplianceProcesses`, KitchenLib: `CustomApplianceProcess`) links an appliance with a process and tells the game what the speed multiplier of the process is when using that particular appliance and whether it is automatic on that process or not.
* An **item process** (PlateUp: `Item.ItemProcess`, KitchenLib: `CustomItemProcess`) links an item with a process and tells the game what the result of applying a particular process to that item is as well as how long it takes.

Some other terms I want to define early so that you don't get confused:
* If a process is **automatic** on a certain appliance, it means that the player does not need to hold the interact button to perform it. Notably, this includes appliances like the oven. In order to learn how to only let the process be performed with the appliance is "active" (e.g., oven door is closed), see the custom appliance tutorial.
* When a process is **obfuscated**, its progress bar is hidden. Think cooking using an oven vs. a hob.

## 2. Creating the base process

To create a process, create a class extending `CustomProcess` with the following properties:
```cs
public class MyProcess : ModProcess
{
    // The unique internal name of this process
    public override string UniqueNameID => "MyProcess";

    // The "default" appliance of this process (e.g., counter for "chop", hob for "cook")
    // When a dish requires this process, this is the appliance that will spawn at the beginning of a run
    public override GameDataObject BasicEnablingAppliance => /* reference to your default appliance */;

    // Whether or not the process can be obfuscated, such as through the "Blindfolded Chefs" card. This is normally set to `true`
    public override bool CanObfuscateProgress => true;

    // The localization information for this process. This must be set for at least one language. 
    public override List<(Locale, ProcessInfo)> InfoList => new()
    {
        // Note: for testing, I recommend setting "my_custom_icon" to "knead" for now until we add the custom icon (step 5)
        (Locale.English, LocalisationUtils.CreateProcessInfo("My Process", "<sprite name=\"my_custom_icon\">"))
    };

    // This is property which you probably don't need. Setting this allows a custom dish to require this process but
    // makes the game think it is a different process when checking for kitchen validity when selling appliances. The
    // main instance where this is used is for the vanilla dishes that require ovens instead of hobs. There is a dummy
    // process, called "RequireOven" whose BasicEnablingAppliance is an oven but whose psuedoprocess is cook. This
    // makes the game spawn an oven but require the "cook" process for oven dishes, such as pizza.
    // public override Process IsPseudoprocessFor => /* the parent process */;
}
```

## 3. Creating the appliance processes

Next, you need to create the appliance processes. This looks different depending on whether you are attempting to attach them to a custom appliance or a vanilla/other mod one.

### 3A. Attaching appliance processes to custom appliances

In your `CustomAppliance`, simply add the `Processes` property:

```cs
public class MyAppliance: CustomAppliance
{
    // ...
    public override List<Appliance.ApplianceProcesses> Processes => new List<Appliance.ApplianceProcesses>()
    {
        // ...
        new Appliance.ApplianceProcesses()
        {
            Process = GDOUtils.GetCastedGDO<Process, MyProcess>(),  // reference to the base process
            Speed = 1,                                              // the speed multiplier when using this appliance (for reference, starter = 0.75, base = 1, danger hob/oven = 2)
            IsAutomatic = true                                      // (optional) whether the process is automatic on this appliance
        }
        // ...
    };
    // ...
}
```

### 3B. Attaching appliance processes to vanilla/other mod appliances

This is a little trickier. Assuming you have a `BuildGameDataEvent` set up, follow a pattern similar to the following:

```cs
protected override void OnPostActivate(KitchenMods.Mod mod)
{
    // ...
    Events.BuildGameDataEvent += delegate (object s, BuildGameDataEventArgs args)
    {
        // ...
        Appliance countertop = (Appliance)GDOUtils.GetExistingGDO(ApplianceReferences.Countertop);
        countertop.Processes.Add(new Appliance.ApplianceProcesses()
        {
            Process = GDOUtils.GetCastedGDO<Process, MyProcess>(),  // see above for descriptions of these fields
            Speed = 1
        });
        // ...
    };
    // ...
}
```

## 4. Creating the item processes

Finally, we need to tell some items/item groups that they can use this custom process to turn into something else. Again, this looks different for custom items vs. vanilla/other mod items.

### 4A. Attaching item processes to custom items

In your `CustomItem` or `CustomItemGroup`, simply add the `Processes` property:

```cs
public class MyItem : CustomItem
{
    // ...
    public override List<Item.ItemProcess> Processes => new List<Item.ItemProcess>()
    {
        // ...
        new Item.ItemProcess()
        {
            Process = GDOUtils.GetCastedGDO<Process, MyProcess>(),  // reference to the base process
            Result = Refs.Tomato,                                   // reference to the resulting item
            Duration = 1,                                           // duration of the process, in seconds
            IsBad = false,                                          // (optional) whether this item transformation is bad (and the game will warn you about it, such as when burning something cookable)
            RequiresWrapper = false                                 // (optional) whether this item transformation can only be done if the starting item is in a wrapper (e.g., chopped carrots => cooked carrots require a wok).
                                                                    //     Generally, you should avoid setting this to `true`. For example, if you want to cook a piece of meat in a wok,
                                                                    //     just make a "cooked meat in wok" item that is the result of cooking a meat + wok ItemGroup.
        }
        // ...
    };
    // ...
}
```

### 3B. Attaching item processes to vanilla/other mod items

This is a little trickier. Assuming you have a `BuildGameDataEvent` set up, follow a pattern similar to the following:

```cs
protected override void OnPostActivate(KitchenMods.Mod mod)
{
    // ...
    Events.BuildGameDataEvent += delegate (object s, BuildGameDataEventArgs args)
    {
        // ...
        Item tomato = (Item)GDOUtils.GetExistingGDO(ItemReferences.Tomato);
        countertop.DerivedProcesses.Add(new Item.ItemProcess()
        {
            Process = GDOUtils.GetCastedGDO<Process, MyProcess>(),         // see above for descriptions of these fields
            Result = (Item)GDOUtils.GetExistingGDO(ItemReferences.Apple),
            Duration = 1
        });
        // ...
    };
    // ...
}
```

## 5. Creating a custom process icon

At this point, you should have everything you need to create custom process! The only thing left is to change the in-game icon for the process. This is a complicated process that requires you to have the ability to create an asset bundle for your mod (see the asset bundle tutorial for information about this).

Creating a process icon has the following main steps:
1. Preparing your Unity project
2. Creating the process icon sprite
3. Creating the TextMeshPro sprite asset
4. Loading the sprite asset into the game

### 5.1. Preparing the unity project

In order to create a process icon in your Unity project, you first need to install the TextMeshPro and 2D Sprites packages. Note: to ensure full compatibility with the game and this tutorial, I recommend installing specifically Unity 2020.3.43f1. 

Go to `Window > Package Manager` and search for `TextMeshPro`. Click TextMeshPro in the list on the left and click install. Then search for `2D Sprite` and install that package.

### 5.2. Creating the process icon sprite

**From here, you have a big decision to make: the size of your process icons. The vanilla game uses 49x49px sprites and, thus, this tutorial will do so as well. You can use bigger sprites, but some of the numbers in this section and the next will be dependent on the size you choose.**

Drag your process icon texture file (usually a .png) into your Unity project. Note that this file _can_ contain multiple icons if you wish. If so, just put them next to each other in a row. 

Open your sprite texture in the inspector and change its properties to look like this:

![image](https://user-images.githubusercontent.com/5414647/219452994-30bdb9db-b554-424a-bc81-4d21a0c128a4.png)

Next, click "Sprite Editor." This will open the sprite editor which will be used to slice your sprite into its individual icons. Click "Slice" at the top, choose "Grid By Cell Size," set the pixel size to 49x49 and click "Slice." 

![image](https://user-images.githubusercontent.com/5414647/219453485-22b20c41-e2b1-4b55-b308-cb69b2facf30.png)

After this, you should see a box around each sprite in your image. Click "Apply" in the top right to save.

Finally, click on each sprite (being careful not to accidentally drag the boxes) and change their names to something more recognizable. In my example, I am creating the sprite for a blend process, so I will rename the sprite to "blend."

![image](https://user-images.githubusercontent.com/5414647/219453684-ddf69c57-9458-47d2-8545-15ece620e31b.png)

Click "Apply" once more after changing the sprite names and close the window.

### 5.3. Creating the TextMeshPro sprite asset

Next, select the sprite in the Unity project explorer. Then right-click and create a TextMeshPro sprite asset:

![image](https://user-images.githubusercontent.com/5414647/219453998-7f594b37-096e-4a27-a708-80002b8fd279.png)

This will create a new sprite asset that has a blue "S" as its icon. **Important: once this asset is created, you need to rename the texture (NOT the sprite asset) to something else. I prefer to add the "Tex" to the end of the name.**

Inspect the new sprite asset and open the "Sprite Glyph Table" tab. For each sprite listed, Change the "Glyph Metrics" properties as follows:
* W: 73
* H: 73
* BX: -5.6
* BY: 54.5
* AD: 59.7
* Scale: 1.8

Next, modify the "Glyph Rect" section of each sprite. Set each W to 48 and each H to 49. Now, for the tricky part. You need to offset each sprite by 49 for the X. This means that the first sprite will have X = 0, the second will have X = 49, the third X = 98, etc. See the image below for a full completed example:

![image](https://user-images.githubusercontent.com/5414647/219455527-8f6c7485-8fe7-4182-a34e-d95bef438fca.png)

Finally, make sure both your sprite asset (the blue "S" in a square) and your texture asset are marked for the `mod.assets` asset bundle. Rebuild your bundle and move over to Visual Studio.

### 5.4. Loading the sprite asset into the game

Next, we need to load the sprite asset into the game. This is pretty straightforward process. In your main mod file, after you load the asset bundle, put the following code:

```cs
Bundle.LoadAllAssets<Texture2D>();
Bundle.LoadAllAssets<Sprite>();
var spriteAsset = Bundle.LoadAsset<TMP_SpriteAsset>("myProcessSpriteAsset"); // use the name of your sprite ASSET here
TMP_Settings.defaultSpriteAsset.fallbackSpriteAssets.Add(spriteAsset);
spriteAsset.material = Object.Instantiate(TMP_Settings.defaultSpriteAsset.material);
spriteAsset.material.mainTexture = Bundle.LoadAsset<Texture2D>("myProcessSpriteAssetTex"); // use the name of your sprite TEXTURE here
```

Finally, attach the icon to your custom process by modifying the `InfoList` property you created earlier:

```cs
public override List<(Locale, ProcessInfo)> InfoList => new()
{
    (Locale.English, LocalisationUtils.CreateProcessInfo("My Process", "<sprite name=\"blend\">")) // use the name of the sprite here, in my case "blend"
};
```

## 6. (WIP) Advanced: processes that result in partially-completed ItemGroups
