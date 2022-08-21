# Design Considerations
Dune is a complicated game with multiple rulesets, house rules, and homebrew. The overriding goal for this bot is that the code should not limit the game that can be played.  This bot is a set of tools to help a mod, but it would be impossible to create a bot to replace a mod and still support all the different Dune variants.

Though it would be possible to use a bot like this in other games, the focus of this bot is strictly Dune. For example, we wouldn't add a generalized n-sided dice roll function to the bot since this isn't something Dune typically has.

## Goals
1. This tool will make it easier for a mod to run a game, not to replace the mod.
2. Ability to use all rulesets, including homebrew, (GF9, AH, Dream, etc...) without code changes, only configuration changes.
3. Allow the bot to be run by anybody without much technical knowledge.
4. Transparency and auditability of the game actions/state.
5. Implement slash commands.

# Bot Components
## Factions
Factions will be registered with the bot, along with the following information:
* ID to reference them (for example, so that a mod can just use "h" for Harkonnen without having to type the whole name out).
* Full faction name.
* Emoji
* Info Channel

## Resource Management
Ability to define a resource per user and for the game as a whole. This might need a better name, but right now I'm using "resource" to mean anything attached to a specific faction or the game as a whole.
### Numeric Resources
Numeric resources are numbers attached to a faction of the game as a whole.  They can be modified by the mod as the game progresses and shown to the player.
#### Game Numeric Resources Examples
* Spice on Tech token
#### Faction Numeric Resources Examples
* Spice
* Front of Shield Spice
* Troops in reserve
* Troops in tanks
* Atreides total troops lost (for KH ability)
#### Faction Numeric Resources Command Examples
* `$create_faction_resource f s Spice 3` - Create a Spice (id: "s") resource for the Fremen (id: "f") and set it to 3.
* `$add bg.s 2 CHOAM` - Add 2 Spice to BG (bg.s) with an explanation of "CHOAM".
* `$sub e.s 5 "Round 5 Card 1"` - Remove 5 Spice from the Emperor (e.s) with the explanation "Round 5 Card 1".
* `$move h.s e.s 5 "Round 5 Card 2"` - Move 5 Spice from Harkonnen (h.s) to Emperor (e.s) with description "Round 5 Card 2".
* `$move_all a.foss a.s "Taking Front of Shield Spice"` - Move all Atreides Front of Shield Spice (a.foss) to Atreides Spice (a.s).  This could be just copied and pasted for all factions every round during spice collection.

### Text Resources
Text resources are arrays of text that can hold information on things the game or a faction has.  It will typically be used for keeping track of cards and leaders.
#### Game Text Resource Examples
* Traitor Draw Pile
* Treachery Draw Pile
* Treachery Discard Pile
#### Game Text Resource Examples
* Traitor Cards
* Treachery Cards
* Leaders
* Leaders in Tanks
* Harkonnen Captured Leaders
#### Faction Text Resources Command Examples
TBD

## Templates
Everything will be shown to the players using templates.  I was planning on using the [Jinja](https://jinja.palletsprojects.com/en/3.1.x/) template engine for this, but I might switch to a different one.

I included the templates for faction info, but there also needs to be a mechanism for registering templates for the turn summary channel and transactions in the faction info channel.

### Faction Info Templates
The faction info, rendered from the template, will be shown in the faction info channel.  As game resources change, the faction info message will be edited.

Here's an example of registering a faction info template for the Atreides:
```
$faction_info_template a "
:atreides: Round {{ game.round }} Info :atreides:
Spice: {{ self.s }} :spice4:
{% if self.fl < 7 %}
Forces Lost: {{ self.fl }}
{% else %}
Kwisatz Haderach
{% endif %}
Traitor: {{ self.traitors[0] }}
Treachery Cards:
{% for card in self.treachery %}
* {{ card }}
{% endfor %}
"
```
In this example, `game` is a prefix for game-level resources (in this case `game.round` for the round number).  `self` is a shortcut for the faction who's info channel it is.  In this example if "a" is the ID of the Atreides you can replace "self" with "a" everywhere and you would get the same result.

So in this example if it was Round 4, the Atreides had 6 Spice, 10 forces lost, Alia as a traitor, and a Karama and Snooper as treachery cards, they would see the following in their info channel:

```
:atreides: Round 4 Info :atreides:
Spice: 6 :spice4:
Kwisatz Haderach
Traitor: Alia (Bene Gesserit)
Treachery Cards:
* Karama
* Snooper
```

## Running the bot
In order to make development of the bot easier and less prone to issues, a game is meant to stay on a single version of the bot and upgraded between versions.  An instance of the bot will be associated with a single Discord Channel Category.  The goal is to make it so that this bot can be run by anyone with minimal technical skills.  The bot and all of its dependencies will be automatically packaged inside a Docker container with each release and can be run using Docker desktop.

Also, all game state data should be stored inside of Discord.  This way we won't have to worry about database access/issues, someone's computer crashing and losing a game, etc...

I'm fine hosting the bot for games. I have a few servers and I can do it, but I don't want to be a single point of failure, and I don't want people to wait for me to setup the bot for games.  If we're in the middle of a game and my house gets eaten by a sandworm, I want the mod to be able to run the bot on their laptop, point it to the Discord Category and continue.

## Data Storage
Data will be stored inside of Discord in JSON format (a human-readable format), with base64 encoding (not a human-readable format). Base64 could easily be decoded using online tools, so if there's anything weird happening during a game, a mod should be able to look at the same data the bot sees to see what's going on.

## Commands
The commands make use of short ids for everything (for example f for Fremen).  There will also be a functionality for adding multiple commands in a single message, that way a mod can copy and paste a bunch of commands to do things like collecting spice every round, etc...
In the future I want to add macros, which would be like templates for multiple commands.

## Other Future Enhancements
* Managing channels/permissions - This shouldn't be too hard, but we'll need to continue using a standard for role names, etc...
* Being able to manage a map - Since this tool should be as flexible as possible, right now I'm thinking of having an image of a map and a layer for outlines of each region of the map, this way the bot could use any map, as long as it has outlines for different locations, along with some information of which regions is which location.
* Triggers - Template that is evaluated every time the state of the game changes and can kick off a macro depending on the results of the template.