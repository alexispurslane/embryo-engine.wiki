## OpenGL is absolutely flawed

The flaws in OpenGL are well known:

1. In the interest of backwards compatibility, almost nothing is ever removed from the library after OpenGL 3.1, so the API surface area is immense --- a gigantic, byzantine labyrinth of pitfalls and boobytraps and awkward or nonsensical naming and API design choices enforced by past decisions, where there are always six ways to do any given thing, two easy and extremely slow ways, two decently or even very fast and relatively ergonomic ways, and two blazing fast and completely unergonomic ways.

2. Much of its API surface area doesn't map cleanly and linearly onto what the underlying GPU hardware is doing --- instead it tries to be intelligent and clever and easy to use, and as a result, if you're trying to do really intense optimizations or something, or even just happen to do something the driver doesn't expect, you can run afoul of that abstract nature.

3. The entire OpenGL driver is built on top of a gigantic global fractal state machine, where every command dynamically and imperatively mutates the global state of the driver, meaning that multithreading of any kind is basically impossible for thread safety reasons, and you have to keep track of the invisible state that's secretly going on behind each of your library calls.

4. For all of the aforementioned reasons, OpenGL drivers are notoriously buggy and variable in their implementation across different hardware vendors and platforms.

## My requirements for a graphics library

The problem is, I also have certain requirements for a graphics library that it simply satisfies best, without question:

1. I want to use a library for graphics programming on the GPU, a graphics *driver*, that lets *you* actually do all the graphics programming and rendering, not a high level graphics library/framework that does all the rendering and graphics programming *for* you and lets you just give high level directions like "render this mesh", because that isn't fun, and bakes in a lot of assumptions, and such intermediate libraries are are anyway, and not an existing game engine either obviously
2. that also has reasonable cross-platform support --- primarily, Windows and Linux, nobody supports macOS anyway --- and is an open standard instead of locked in to a single vendor.
3. I want to use a graphics library that still feels reasonably high level for a graphics driver — meant for human consumption, actually made to make doing real computer graphics programming enjoyable, and dynamic to use, so that it's feasible and nice for an indie hobbyist solo developer with no industry experience like me to use
5. that also has a long history of examples available on the internet and extensive documentation, reference material, and learning material.

Let's look at each of the alternatives in turn and see how they stack up to these requirements.

### DirectX 12

While there is a long history of examples for DirectX available on the internet, as well as extensive documentation, reference, and learning material, and it is definitely low level, not bringing any game engine-level assumptions to the table, DX fails miserably on the second point. It only runs on Windows (or through DXVK on Linux, but that doesn't truly count), and is completely owned, controlled, and locked in to a single vendor --- Microsoft. Furthermore, I'm not really sure how well it would fair on the third point: I've heard it is certainly nicer to use than Vulkan, and it is probably fairly graphics focused, but from what I've heard it's about the same level of abstraction as Vulkan and relatively homologous, so I'm not sure I'd really want to use it --- it feels like it might be functional for something for an indie/hobbyist developer like me to directly use, I don't know if it would be ideal.

### Metal

Metal suffers from all of the same problems as DirectX, except that Apple's documentation is in my experience usually not great, it probably won't have that many learning or reference materials just because the Apple ecosystem is so small by comparative market share, especially market share of games, and it hasn't been around long, and the amount of examples online for it will probably be minuscule for the same reasons. Additionally, it's fucking Apple, I want no part in that.

### Vulkan

Let's start with what Vulkan does right: it's low level enough not to carry with it all these baked in assumptions about what and how I want to render or how I want to structure my game engine and so on, and it is an open, cross platform standard not locked down specifically to any vendor. As such, Vulkan was, to be honest, the only really live option besides OpenGL and WebGPU (which I'll get to later) that I actually considered using.

The problem is that the standards committee that put Vulkan together decided that, since the vast majority of indie, hobbyist, and solo developers nowadays use really high level graphics frameworks like SDL_Render, or premade game engines, the only people really using their graphics driver are the people writing those graphics frameworks and game engines, which are usually industry experts with big teams and big budgets, who don't really need to care about ergonomics or ease of use and are slavering at the jaws for any scrap of performance and control that can be thrown their way.

As such, what they believed their audience to be needed two things:

1. Low level control, because that's how you're able to make truly insane optimizations down to the level of microseconds and below, and
2. Absolutely minimal driver overhead, because if you're operating at that level of performance, even relatively constant and small factors like *driver overhead* can become an issue.

To satisfy the first requirement, they decided to make Vulkan not be a graphics driver at all, but a *GPU* driver --- a thin layer of API calls, essentially, over the raw hardware and behavior of the GPU. That way, users of Vulkan could get the absolute maximum of control. Nothing, *nothing* would be outside of their grasp. If OpenGL was C++, Vulkan was *assembly.*

Likewise, in order to satisfy the second condition and get rid of as much driver overhead as possible, the Vulkan driver could not be anything more than an extremely thin layer over the GPU. If it was *anything* more, the costs would begin to add up and their audience would complain. If it was even *optionally* high level and intelligent, that would imply additional layers of branching and abstraction and logic that could slow the driver down and add overhead. So in order to serve the most extreme performance use case possible, any driver intelligence needed to be removed for everyone, across the board, no matter the use case.

So away went the easier ways of doing things, the command list validation, any attempt at error correction or automatic optimization, away went the state, away went the nice APIs, away went the predetermined shader pipeline --- away, in a word, went the intelligent driver. In many ways, conceptually, that was a very good thing. It made it conceptually cleaner, simpler, updated it for the modern age, removed decades and decades of obsolete cruft and poor naming and API design.

However, that has implications. The Vulkan driver doesn't even specialize in graphics at all anymore --- it's *just* a library for controlling and computing on your GPU, and that's *basically it*. If you want to use something like OpenGL, a reasonably high-level and designed for human consumption graphics driver, while still remaining roughly on that driver level, then you have to write it yourself as a library wrapper over Vulkan. The standards committee hoped that someone would step in and build a standardized one on top of Vulkan, to replace OpenGL, but so far that hasn't *exactly* happened (see later).

Anyway, this design move *did* turn out to be great for AAA game development studios like IDtech and game engine development houses like Epic, because it grants them far more direct, low level control over everything, without basically any driver overhead getting in the way. However, it simply just isn't designed to be great for indie graphics programmers like me, because this low level access and barebones, minimal driver just raises the performance *ceiling* --- it just makes it *possible* to squeeze more performance out of the damn thing, it doesn't actually make anything an average graphics programmer might do faster as a baseline, and, by removing all that driver overhead, that now means that *all* graphics programmers are forced *up front* to pay the cost of that higher performance ceiling, by forcing everyone to operate at that lower level, even if most indie graphics programmers won't have the time, energy, resources, expertise, or manpower to actually reach for that ceiling. Everyone pays the price, but only some people get the benefit.

In comparison, OpenGL feels just simply easier and nicer to use, despite all its flaws, and it doesn't force me to go for the constructs that have maximum performance right from the start, or specify huge buffers of versioned structs up front to specify the entire layout and behavior of everything ahead of time, or make multiple round trips to the driver just to send commands because first I need to send a buffer containing a struct to inquire where to send my actual command struct buffer to, receive and parse the struct buffer answer, and only then send my command, again, not as a function call, but as a struct.

### WebGPU: A new hope?

There is, however, one hope for the future of graphics programming: WebGPU. Despite what its name implies, WebGPU is designed not just to be an interface for the GPU on the web --- a replacement for WebGL --- but is also designed to act as a cross-platform graphics library with roughly the abstraction level of a classic graphics driver on the desktop as well --- essentially, a relatively lightweight, direct layer on top of DX12, Metal, and Vulkan --- since they all operate at a similar level of abstraction and on similar concepts --- to make them present a unified interface to the programmer, so you can write graphics driver level code without worrying about the vagaries of cross-platform interfaces. It ticks a lot of my boxes: it isn't a super high level engine or graphics library, it's open source, an open standard, and *extremely* cross platform. In fact, thanks to Apple having a shitton of pull on the committee that designed it, it takes the most after probably by far the nicest and highest level graphics library of the three I've discussed here, Metal.

The reason I'm not using WebGPU is pretty simple:

1. Although it's a lot nicer and more high level than Vulkan, it's still pretty low level in comparison to GL, in a way that'd make it less pleasant to use, and its emphasis on creating structures up front to specify the entire pipeline and all of its behavior, which are from then on completely and utterly immutable, and must be created anew and then switched out wholesale if you want to change something means that it would just be significantly worse for exploratory programming and prototyping.[^1]

2. Although it has two introductory books that seem pretty good for what they are, they're pretty shallow --- they don't go into a lot of detail on the library's concepts, rationale, all the implementation details, how every function works, and more importantly, how to actually do real world things like deferred shading with them, as demonstrations of the actual concepts. So the reference materials and documentation just aren't there yet.

3. Worse, it's significantly less featurful, as a graphics library, than OpenGL is, probably due to being still significantly lower level, and it also has fewer options of how to achieve things than OpenGL, meaning although it's higher level than Vulkan, as with Vulkan, I'd be forced to pay the up front cost of its greater performance possibilities.

4. It's such a young library that there won't be many cookbook or learning materials, nor many examples, out there on AbeBooks or on the web. And while, yes, the concepts in WebGPU are fairly homologous to OpenGL, because they're both still graphics drivers, so translating from one to the other probably wouldn't be that hard, and all my graphics programming knowledge would be easily transferable, that's still fundamentally a barrier, as I'd have to fully learn and understand OpenGL, in order to be able to understand what the examples and learning materials were doing, and then instead of just directly using that newfound knowledge of the OpenGL API's functionality and behavior, as well as that new knowledge of how to do that specific graphics programming thing, I'd then have to go and painstakingly search through the WebGPU docs to learn what the equivalent constructs are, probably going through some annoying restructurings and refactorings in the process, so I could implement *that* instead --- in essence, forcing me to learn two graphics libraries in order to only *use* one.

5. Thanks to the ecosystem being deeply immature, not very many window handling libraries support WebGPU — it's basically just winit (meaning I'd have to give up all the cross platform tools I want to take advantage of with SDL2 such as image loading, sound, controller support, touch screen support, network support, etc) and SDL2 via an unofficial poorly maintained extension that *also imports GLFW*, and GLFW (which has the same issue as winit). Additionally, the alternatives may not support splitting the event and render loops into separate threads like SDL2 lets me do. 

## Conclusion

Overall, then, I really don't have a choice — yet. I have high hopes that WebGPU might eventually grow into something I'd want to use, eventually, years in the future — but it just isn't ready for me, right now. And honestly, the immediacy, dynamic flexibility, imperativeness, and just ease of use of OpenGL is really charming for me. Additionally, many of the criticisms of OpenGL are out of date -- sure the old bad APIs those criticisms refer to are still around, but with Modern OpenGL 4.6 techniques, I can use 98% of the AZDO techniques Vulkan boasts that the average graphics programmer like me could even manage, right here from OpenGL, using direct memory access and stuff — and moreover, those same techniques make the OpenGL API so much simpler, cleaner, more streamlined, and easier to use; so much so that if I restrict myself to the modern subset (something I haven't fully ported the engine's codebase to yet, since I learned OpenGL from outdated 4.3 books), it honestly feels really nice, not crufty at all! To see what I mean, see here: https://juandiegomontoya.github.io/modern_opengl.html

Then there's the fact that, many of the flaws in OpenGL that I listed above are almost *positives for me*:

1. Having multiple ways to do something means that I can decide how much I care about performance in any given case and then use the easiest, simplest, nicest to use version of the API that satisfies those performance concerns, instead of being forced to pay the price of maximum performance up front by being forced to e.g. use the equivalent of [`MultiDrawElementsIndirect`](https://docs.gl/gl4/glMultiDrawElementsIndirect) (which should really, according to the naming conventions, be called `MultiDrawElementsIndirectInstancedBaseVertexBaseInstance`) every time I want to draw anything, or having to specify my own entire render pipeline from scratch every time instead of just plugging in the parts I want to change when I need them, etc.

2. The fact that OpenGL is so high level makes it a far nicer, friendlier API for just using directly in an everyday fashion, without feeling the need to immediately build an abstraction over it, or use someone else's, because of the excruciating pain. It feels very good and easy to modify my renderer, experiment with things, and try things out, because everything is so simple and high level. Even AZDO OpenGL feels closer to the classic turtle program than I expected programming a GPU to feel!

3. This is interlocked with the second point --- the fact that OpenGL has this very command-oriented, stateful, imperative structure is, from an abstract software design perspective, and from the perspective of advanced engine programming experts, suboptimal. However, it leads to an experience of using the API that feels very nice. I can just do things in the rendering part of my program without having to go through all this ritualistic ceremony first to specify up-front everything I want to do.

4. This one is irredeemable, to be honest.

And in the end, I feel very happy using OpenGL, despite its issues, and will probably continue to do so indefinitely into the future.

[^1]: https://webgpufundamentals.org/webgpu/lessons/webgpu-from-webgl.html