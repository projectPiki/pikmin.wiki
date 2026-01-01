The `main` function is in "src/sysBootup.cpp".

A lot of classes in Pikmin 1 inherit from a family of intrusive linked list classes called "Nodes".  There is `ANode` (lowest base class), `CoreNode` (most common, extends `ANode`), `Node` (second most common, extents `CoreNode`), and a few other ones that only really serve one purpose.

### plugPikiColin
Contains a lot of system programming things.  (TODO: Put some respect in my man Colin's name).

### plugPikiKando
Contains the code for `Navi` and `Piki`.  Several `Item`s also live in this directory, including:
- **bombItem.cpp** - Bomb Rocks
- **fishItem.cpp** - Unused
- **goalItem.cpp** - Onion
- **keyItem.cpp** - Key (Unused), Door (Unused), Big Door (Unused)
- **kusaItem.cpp** - Climbing Stick
- **mizuItem.cpp** - Nectar Drop
- **ropeItem.cpp** - TODO
- **seedItem.cpp** - Pikmin Sprout
- **ufoItem.cpp** - S.S. Dolphin
- **weedsItem.cpp** - Nectar Grass, Nectar Rocks, Weeds (Unused)

### plugPikiNakata
Contains several home-spun libraries named for Nakata (`nlib`), as well as the `Teki` AI code for:
- **taichappy.cpp** - Dwarf Bulborb, Dwarf Bulbear, Water Dumple
- **taicollec.cpp** - Breadbug
- **taiiwagen.cpp** - Rock Shooter (Unused), Rolling Rock
- **taikinoko.cpp** - Puffstool
- **taimizinko.cpp** - Honeywisp, Honeywisp Generator
- **tainapkid.cpp** - Swooping Snitchbug
- **taiotimoti.cpp** - Wogpole
- **taipalm.cpp** - Pellet Posy
- **taishell.cpp** - Pearly Clamclamp, Pearl, Rocket Pearl
- **taiswallow.cpp** - Spotty Bulborb, Spotty Bulbear

### plugPikiNishimura
Contains all of the code for `Boss`es, including:
- **CoreNucleus.cpp**, **CoreNucleusAi.cpp**, **Nucleus.cpp**, **NucleusAi.cpp**, **Slime.cpp**, **SlimeAi.cpp**, **SlimeBody.cpp**, **SlimeCreature.cpp** - Goolix (I'm being deadass)
- **King.cpp**, **KingAi.cpp**, **KingBody.cpp** - Emperor Bulblax
- **KingBack.cpp**, **KingBackAi.cpp** - Fake Emperor Bulblax (Unused)
- **Kogane.cpp**, **KoganeAi.cpp** - Iridescent Flint Beetle
- **Mizu.cpp**, **MizuAi.cpp** - Water Geyser
- **Pom.cpp**, **PomAi.cpp** - Candypop Bud
- **Snake.cpp**, **SnakeAi.cpp**, **SnakeBody.cpp** - Burrowing Snagret
- **Spider.cpp**, **SpiderAi.cpp**, **SpiderLeg.cpp** - Beady Long Legs

### Global Structs and Singletons
TODO: Explain `gsys`, `playerState`, `seSystem`, `gameflow`, etc.