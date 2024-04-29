## Why this engine?

### Open world FPS-RPGs and immersive sims: under-served game types with unique technical challenges

Two of the most interesting and under-served styles of games in the indie game development landscape are immersive sims and Bethesda-style open world RPGs. (In fact, I don't think *anyone* tries to make games like the ones Bethesda makes, but that's a whole different story.) As someone who is deeply interested in both those genres, this seems like a shame to me.

Of course, there are obvious reasons for their rarity --- namely, that both genres require a ton of work, with large and complex levels or worlds, tons of missions/quests, lots of game mechanics, and complex interactions to deal with, requiring immense amount of programming, game design, and artistic effort. I can't help with those problems directly, although I think they can be mitigated by just purposefully taking a smaller focus and managing player expectations to match. 

However, there are reasons I *can* help with too: namely, that the existing mainstream game engines available to your average game developer just aren't very well-suited to the task of making these styles of games, at a basic engine architecture and optimizations level, and more interestingly perhaps, that mainstream engines aren't really optimized for enabling development of games in a dynamic, componentized, moddable, open, version-controlled fashion, without specialized tools and formats that lock you into one specific ecosystem, which would enable games to more easily be developed by larger indie teams, OSS communities, or develop large modding communities.

This is what motivated me to start writing this engine: I want to write a game engine that captures as many of the unique technical decisions and features of the engines that make my favorite games possible as I can, and combine them with modern game engine architecture methodology and a focus on scriptability, moddability, and easy to modify open formats, to create the best engine for this sort of thing I can imagine.

So, what does that look like?

### From Bethesda

What is unique about a Bethesda game? There are a lot of things, but on a technology level, I think these three are perhaps the most important:

1. their unusually simulation-heavy worlds, with roaming NPCs that are all as fully-simulated as the player character itself, with their own goals and routines, where every item you have in your inventory and decoration you find around the map, is a real, simulated physics object you can pick up and play with, and where RPG-like statistics and physics are translated into visible, tangible FPS or third-person gameplay mechanics
2. all set in gigantic, seamless open worlds with rich amounts of content that can be composably added easily by teams independently of each other without having to do engine coding or modification of any of the other pieces of content
3. an easily moddable nature, where adding new content, from quests to NPCs to entirely new kinds of entities and game mechanics, is relatively easy

Despite the bad rap it gets[^15] and the detriments it may have, I believe Bethesda's fork of the Gamebryo engine contributes significantly to these unique qualities. Namely, I think Gamebryo's highly data-oriented design, where adding new entities, quests, dialogue trees, and even gameplay can be done very effectively without ever having to modify the engine or any other game code or content necessarily, through the use of an almost database like interface for static information that can then immediately take advantage of existing game mechanics and systems, and a relatively dynamic and easy to use scripting language for gameplay and more detailed AI behavior, all of which is easily stackable and composable (as long as it doesn't get too crazy).

### From immersive sims

The lesson to learn from immersive sims (and things like Caves of Qud), on the other hand, is that if you want a game with many complex game mechanics and systems that can all interact to create emergent gameplay and problem-solving, and a game world that can be constructed to run based on simulational rules, you need to create an engine that fosters:

1. the encapsulation of different properties an entity might have,
3. the dynamic composition and recomposition of those properties, and
2. encapsulates *somewhere else* the gameplay mechanics, systems, and rules that apply to those properties and combinations thereof.

This makes it clear that, just as System Shock before us, an Entity Component System is the right move for us. More importantly, a sparse-set entity component system, because we need an ECS targeted at making querying all sorts of complex relations and constraints on the entity database, and dynamically recomposing entity components, as easy and performant as possible.

## Experiments

In addition, there are several unique choices in game engine architecture that I wanted to try out. Namely:

1. Using Rust's rayon to try to implement a sort of homebrew version of the fiber/job systems of the Destiny and Naughty Dog engines. I won't be going as all-out as those engines do and completely dissolving master threads that dispatch everything else, but I will be trying to be far more extensively multithreaded than even, for instance, the Bevy engine, which can only sometimes run some systems in parallel, whereas the goal of my engine will be to not only run any systems I can get away with in parallel, but also use scatter/gather parallelism and fibers to as much as possible parallelize each individual system as well, since they'll be hardcoded into the engine. Hopefully this will mean an engine with far better headroom for scripted code to do advanced, complex systems.

2. Attempting a more multithreading-first, advanced take on the "master thread" architecture than e.g. Unreal Engine uses, by having the render and update threads be completely decoupled. Instead of waiting on each other at all, the update thread just runs as fast as it can (limited by a preset update rate) and posts new world states to a dead drop whenever it has a new one to offer (replacing any old one that's still there), while meanwhile the render thread just renders each frame as fast as it possibly can based on the latest world state that was available in the dead drop when it was time to start rendering a new frame. This means that the performance of the update and render threads are no longer coupled together, so if the render thread is running slow, the game can, under the covers, still be exactly as responsive to changes in the world and user input as it was before, and as soon as it possibly can the render thread will just skip to the absolute newest state, meaning that game slowdown will now mean responsive but choppy frame rates instead of cumulative input lag or unresponsiveness.

3. A sparse set entity component system with entity tags and relationships and a backtracking query system for advanced queries and easier game AI

4. An intensely data-driven focus, far moreso than any other game engine: the game engine should be completely decoupled from the game itself: the game engine should just be a completely precompiled, statically linked executable with no external dependencies that is a complete black box to the game developer (I mean, they can look at the code, but have no inherent need to modify it or even link to it or anything) that they can just drop their scripts and text-file-specified game worlds/levels and entities into the same directory with to have them loaded and run --- something which should extend to game modders as well.

5. WebAssembly as a scripting platform, to allow you to choose any language you want

6. Plain-text files for absolutely everything

See the other wiki pages if you're interested in any of these points.

## A unique take on Rust game development

As someone who is a huge proponent of Rust and actively using it within the game development ecosystem, you might be surprised to hear this, but I think the existing Rust game development landscape[^13] is **fundamentally misguided and doing it wrong**.

Rust is the next-gen replacement for C++, in my opinion --- of best use in embedded and systems programming contexts, and maybe application or CLI development if you're brave or have specific needs. But instead of trying to follow C++'s lead in the game development industry --- as the language of primarily game engines and very low level tight game loops --- the people pushing forward the Rust game development ecosystem seem to be trying to replace C# instead, forcing the use of Rust for high level game logic and gameplay programming through library design.

We can see this with the Rust bindings for scripting Godot, where Rust should actually probably be integrated into the Godot engine, not used as a scripting language for developing *with* the engine, and we can see it even more strongly in the current most hyped Rust game engines, Bevy and Amathyst, too: despite their billing, they are actually more akin to game *frameworks* --- that is, large callable collections of code that you attach to your game's own code by including the framework like you would a library and providing the framework with callbacks to your code, and then compiling your code along with the entire game framework into a single executable --- which means that you're forced to write your game logic in Rust, not just your engine.

In being structured this way, while marketing themselves as the premier Rust game engines, I believe these projects are actively hurting the entire Rust game development ecosystem: the problem with this is that although Rust is an excellent language, Rust is simply not very well-suited to the demands of game development at all[^12][^14]. This means that despite these libraries are sucking up the vast majority of attention, hype, recommendations, contributions, funding, and activity, they aren't actually used very much, and are probably not going to become very widely used or successful in the future, because experienced game developers will take one look at this game "engine," or maybe try it out with a few games, and quickly realize it isn't all it's cracked up to be, and that Rust isn't suited to this, leave a negative comment or two, and leave the ecosystem for good, all the while these same game frameworks continue taking up all the community's resources and focus, ensuring that nothing better comes along, because nobody in the community seems to have realized that these engines aren't going to work yet.

My aim is to do away with this. While my engine may not have a proper editor for a long time, that doesn't change the fact that there needs to be a clear separation between gameplay, game logic, game assets, and the engine itself, for it to be feasible using Rust. I intend to assert this distinction as strenuously as possible, thereby hopefully presenting a workable model of Rust game engine design.

---

## Footnotes

[^12]: This article outlines the problems very eloquently and in a very informed manner: <https://loglog.games/blog/leaving-rust-gamedev/>. I would quibble with some of the points made --- I think generational arenas, ECS, and command lists are all incredibly good and beneficial patterns that almost entirely resolve the problems they're meant to deal with, and the problems he has with them really aren't that serious, so I don't think the fact that Rust forces you into them is that bad --- but I think the overall point is solid. Rust is a language designed around statically verifiable, or at the *very least* asserted at runtime, safety and correctness, as well as maximally predictable, clean, maintainable, well-architected code, explicitly and admittedly at the cost of flexibility, dynamicism, concision, ease of modification, and "just letting you do shit." It's closer to the Idris or Ada end of the spectrum than the Ruby or Common Lisp end. That's good when we want to write operating systems, large applications, compositors, crucial server components for e.g. parsing data formats, or whatever, but it runs directly against the grain of what is needed in game development: games typically have a pretty short development cycle --- they'll only be actively worked on for maybe a few years at most --- and additionally a pretty short life cycle --- users may play them for years or decades, but each run of the game probably won't be more than a few hours long, and state is regularly saved, so a crash here or there isn't an issue --- and games typically aren't security critical unless they're online games with microtransactions, so you don't really care too much about the statically verifiable correctness, safety, stability, and maintainability of your code. Meanwhile, what you do have a lot of in game development is quick prototyping, fast iteration, experimentation, complex systems that need to be able to influence each other from across the program, quickly evolving and changing requirements that are often never fully explained, and more, things Rust is extremely bad at. Not to mention Rust's compile times, and the fact that if you're using a game "engine" (framework) like Bevy, you have to compile the entire game "engine" and statically link it into your compiled game code, essentially completely ruling out hot reloading and modding and forcing you to compile the entire engine just to test your code. This makes Rust a very bad choice for developing individual games/game logic. On the other hand, game *engines* often are code bases that are worked on for years or even decades by huge teams, and, as a platform for games (the actually performance-heavy, buggy code) to be written on, and an application that will probably be used extremely and for long periods of time with much more difficult to save state, need to provide as solid, bug-free, and very performant experience to be useful, so Rust makes sense for game engines.

[^13]: https://arewegameyet.rs/

[^14]: and many experienced game developers who have tried Rust, or experienced Rust developers, seem to agree with this article, too, so it isn't just me and this one guy: <https://news.ycombinator.com/item?id=40172033>

[^15]: almost all of it undeserved in my opinion
