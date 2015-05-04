# Templates vs Instances

There are two Item tables in the game: **ItemTemplate** and **Item**. ItemTemplate represents an item template within the game, a schematic which defines the properties of the item. When an item is instantiated, an object of type "**Item**" is created, and this object then remembers who owns it. There are different types of owners in the game:

* Room
* Actor
* Store
* Bank (TBD)

Only one type of owner is valid at a given time, so special care must be taken to ensure that the integrity of this record is preserved.

# Stats

Items will have a flexible container for storing Stat values. The database field for this is **JSONStats**, and will be exposed as the **Stats** object on the C# entities. These are dynamic fields which can contain any numeric (Int64 or Double) value you place into them. 

The calculated value for any given stat will take the value of **Stats.{StatName}** from the ItemTemplate (and assume it is 0 if not present), and then add the same value from the Item instance to achieve the final value. So for example, if you have an Item Template whose JSONStats are:

    {
        "Perception": 10,
        "Accuracy": -10
    }

And then an Item Instance whose JSONStats are:

    {
        "Perception": 5,
        "MaxDamage": 1,
    }

Then the fully calculated values for these stats will end up being:

* Perception: 15
* MaxDamge: 1
* Accuracy: -10

This system allows us to do some pretty neat things. For example, say you instantiate a weapon, and it has an assigned MaxDamage value of 10. That value stays in the ItemTemplate, but whenever you access MaxDamage on the Item instance, it comes to 10. Now later on, the player "enchants" the weapon with a magical spell, to give it +1 MaxDamage. The Template will remain at 10, and the Instance will be 1. Computed together, this comes to 11 for that particular weapon. Now say later on, after some balance testing, we determine that this weapon is too weak, and should have +11 MaxDamage by default. So the game designer can go into the database, update the Template to +11, and then the owner of this weapon will automatically have +12 MaxDamage, because their +1 in the item instance remains.

# Attributes

Items will have a second JSONContainer, called **JSONAttributes**. This will store any type of primitive value, such as numbers, strings, booleans, etc. These values aren't calculated like the Stats values are, but instead coalesced. Coalesced values attempt to take the value of the attribute from the Item instance first, and if it doesn't exist, then it attempts to take the value from the Item template next. 

# Hiding

When hidden in the game, items are assigned a "**HiddenTime**" value, stored as the current timestamp of the game. This value determines how long an item has been hidden for. The longer an item has been hidden, the harder it will be to find, up to a certain cap. The rationale for this is that when an item gets hidden, oftentimes things will cover up the signs that it has been hidden. Dirt and sediment may cover the item, for example. Or grass may grow around it. Or any number of things can happen which cover the item up and make it harder to find.

A person with 100 perception, attempting to find an item with a hidden timespan of 0 (meaning it was just hidden), in a room with 0 light, should have a success chance of 100%. 

Similarly, with all the same stats, except a room light value of -201 should have a 0% chance of finding the item (because -201 light means you cannot see anything). 

Because of the direct relationship that room lighting has upon perception, lighting will not be an independent variable in any searching operation. Instead, room lighting will be applied directly to the "calculated perception" value of a player. So the chance of finding an item on the ground will be something like:

    chance = Player.CalculatedPerception - TimeCalculation(Min(TimeHidden, 1 month))

The time calculation will be some formula (probably of the form [100 - (c/x)]) which will determine how hidden the item becomes over time. There will be a cap (probably 1 month), which will prevent items from becoming so difficult to find that they become lost to the game. 