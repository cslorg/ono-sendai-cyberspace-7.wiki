# Glossary

This glossary defines terms used in the codebases, in the broader CSL ecosystem, and by esports participants in general.

When adding terms, please:
1. keep them alphabetical
1. provide a definition. If the term is an acronym, explain the acronym
1. include any previous aliases for the term
1. cross-reference to other terms as necessary

For legacy term definitions prior to the creation of this wiki, see the [glossary in the old README for the BE](https://github.com/cslorg/neuromancer/blob/61725d7711d2b163d50f9a7687d3a72ff39c889e/README.md#glossary)

## CSL
Formerly: Collegiate Star League

Umbrella organization for [CSL College](#csl-college), [CSL ESports](#csl-esports) and [CSL Services](#csl-services)

## CSL College
Formerly known as: CSL

The collegiate-facing portion of the platform. Historically more focused on [league](http://example.com) play than [tournament](http://example.com) play, CSL College began as just "CSL" and was rebranded under the broader [CSL](#csl) umbrella after the company was [bought by Access Holdings](https://github.com/cslorg/ono-sendai-cyberspace-7/wiki/20201007:-All-decisions-prior-to-the-creation-of-this-wiki#2020-wgn-is-re-branded-as-csl-esports)

## CSL Esports
Formerly known as: WGN

## CSL Services

## Division
A tiered group of [leagues](#league) within a [season year](#season-season-year)

See: [20200721: "Division" is made into a formal concept](https://github.com/cslorg/ono-sendai-cyberspace-7/wiki/20201007:-All-decisions-prior-to-the-creation-of-this-wiki#20200721-division-is-made-into-a-formal-concept)

As of 20201007
* Divisions, from highest-to-lowest tier, are as follows:
  * Star League
    * Though it's called "Star League" for historical ties w/ "Collegiate Star League", this can be thought of as the "division of star leagues for all [sports](#sport)"
  * Challenger Division
  * Open Division
  * Other Leagues

## Game
**Not to be confused with** a [sport](#sport) at the data-model level, a game is the _actual_ competitive event within a [match](#match) between two [teams](#team)

## League
Formerly known as: [Season](#season-season-year)

A time-delimited (more accurately: [season year](#season-season-year)-delimited) set of [matches](#match) within a [division](#division) in which a group of teams, possibly in the same [conference](#conference)(**NEEDS VERIFICATION**), compete for supremacy.

As of 20201007
* Model still called "Season" in the BE/FE codebases (see [season](#season-season-year))

Examples:
* Dota 2 | Star League
* CS:GO | Challenger Division
  * This is the name of the actual _league_, which itself is inside of the Challenger [Division](#division)

## Season (Season Year)
Now known as: [League](#league). Old references to "season" should be eventually be updated to use "league". New non-user-facing references to "season" should use "season year" instead.

Also known as: Season Year

Used to be synonymous w/ [League](#league) before issues arose w/ Riot over the terminology (**NEEDS CROSS-LINK TO MAJOR DECISION**).

As of 20201007
* "Season" refers to a period of time (eg "The 2020-2021 Season") and is usually user-facing.
* "League" now denotes an actual [League](#league) where players compete.
* In BE/FE codebases, "Season" is still the name of the model, though semantically it's a [League](#league)
* The FE has been updated to remove hardcoded value for `seasonYear`, using the `constants` hook. However, the value on the BE for the constants query is still hardcoded and will need to be updated to be dynamic. 

## Match
A set of [games](#game) between 2 [teams](#team). Winner is usually determined via "best-of-N" [games](#game) (**NEEDS VERIFICATION**)

## Sport
Also known as: e-sport

Also known as: "Game" in idiomatic gamer terminology

**Not to be confused with** [game](#game) at the data-model level, a "sport" is what you think of when you think of a video game title. More specifically, it's a video game title which supports competitive play on the platform.

Examples w/ acronyms:
* valorant: VALORANT
* gears: Gears of War
* mtga: Magic: The Gathering Arena
* sfv: Street Fighter V
* nba: NBA
* nhl: NHL
* fortnite: Fortnite
* madden: Madden
* ow: Overwatch
* rl: Rocket League
* lol: League of Legends
* sc2: StarCraft II
* dota2: Dota 2
* csgo: CS:GO
* hs: Hearthstone
* smash: Super Smash Bros.

