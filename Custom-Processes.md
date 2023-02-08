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
    public override GameDataObject BasicEnablingAppliance => Refs.Counter;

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