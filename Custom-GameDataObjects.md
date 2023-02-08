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
    public override LocalisationObject<ProcessInfo> Info
    {
        get
        {
            var info = new LocalisationObject<ProcessInfo>();

            // Note: for testing, I recommend setting "my_custom_icon" to "knead" for now until we add the custom icon
            info.add(Locale.English, LocalisationUtils.CreateProcessInfo("My Process", "my_custom_icon"));

            return info;
        }
    }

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

## 5. (WIP) Creating a custom process icon

At this point, you should have everything you need to create custom process! The only thing left is to change the in-game icon for the process. This is a complicated process that requires you to have the ability to create an asset bundle for your mod (see the asset bundle tutorial for information about this).

Creating a process icon has the following main steps:
1. Preparing your Unity project
2. Creating the process icon sprite
3. Creating the TextMeshPro sprite asset
4. Loading the sprite asset into the game

**_This section is still in construction. Let @ZekNikZ#0878 know on the PlateUp! modding Discord if you would like him to expedite finishing this section._**

## 6. (WIP) Advanced: processes that result in partially-completed ItemGroups