# You can use this to transmute things with the recycler. #

Hi John that great you can go ahead and order it.

Generally, recyclers' 75% loss rate mean that this doesn't matter much and any transmutation done this way is wretchedly inefficient. Even a positive resource loop is potentially fine; post Space Age raw materials are heavily devalued anyway and you'd have to explain to me why exactly "energy goes in, item comes out" is fine for mining drills that you just plonk down but unacceptable for a complicated thing you have to design.

I will only intervene for balancing purposes if a recipe is obscenely overpowered, or is strictly better than another with literally no downside ("you only have to do an extra process to the inputs" counts as a downside, energy and space are cheap but not free.)

It is not intended that all recipes be perfectly equally useful or applicable.

# This system is cool. I want to make my mods compatible with this #

Alternate recipes/technologies are just implemented as normal recipe/technology prototypes. Technologies should require the unobtainable dummy-tech-point item instead of science packs to ensure they cannot be researched normally and should have `enabled` set to false.

There are two mod_data prototypes used to register technologies so the runtime scripting knows which ones count as alternates:

adequate-alternatives-unlocking-techs: Specifies technologies which, when researched, grant a tech point and reveal alternative technologies. Keys are technology names. Values are arrays of tags to adjust the weight of the specified technology when determining which technologies to reveal.
example: \["ancient-science-pack"\] = {"early", "early", "early"}
By default, technologies which unlock new science packs have 3 copies of relevant tags creating a stronger bias towards alternate techs with that tag, whereas repeatable alternate-unlocking techs have 1 copy. You are of course not beholden to this and are free to override it for the default techs, etc.

adequate-alternatives-techs: Specifies technologies which can be unlocked with the alternate technology system. Keys are technology names. Values are tables specifying the weight of the technology and how much that weight is adjusted by tags.
example: \["concrete-sphinx"\] = {name="concrete-sphinx", weight=5, early=5}

This means that when a player researches ancient-science-pack the concrete-sphinx technology will have a weight of 20, while when researching production-science-pack whose tags are an empty array, the weight will be 5.
Eligible alternate techs are put into a list a number of times equal to their weight and then a random element is chosen; therefore non-integer weights are not allowed.
Alternate techs are not considered eligible unless their prerequisite technologies are researched. If no techs are eligible and the game tries to reveal new alternate techs, all ineligible hidden techs will have a weight of 1.

The tags used in the mod by default are early, late, combat, nauvis, vulcanus, fulgora, and gleba.

TODO: explain the stupid kludge that is adequate-alternatives-nothing-modifier-sprites

# This system is uncool. I want to make my mods incompatible with this #

Add "! AdequateAlternatives" to your mod's dependencies in info.json.
