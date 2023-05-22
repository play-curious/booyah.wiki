Booyah is a game HMTL5 game engine, written in TypeScript.

This wiki explains how to get started working with Booyah version 3 (v3 for short). If you're looking for v1, checkout the previous [v1 Getting Started Guide](v1) and [v1 Cookbook](<v1-Cookbook-(Recipes-for-common-actions)>).

## Getting Started

Start by following the instructions in the Booyah README to initialize your projet directory and install dependencies.

## Development cycle

We suggest using a packaging tool such as [Parcel](https://parceljs.org/) or [Webpack](https://webpack.js.org/) to bring together all your assets into bundles, as well as provide a auto-reloading web server.

## Coding Standards

To save time dealing with coding standards, we use [Prettier](https://prettier.io/). It integrates nicely into most IDEs, so that Prettier will reformat the code upon save.

In the same vein, we use [ESLint](https://eslint.org/) to catch certain coding errors.

We use [Jest](https://jestjs.io/) for unit tests on certain parts of Booyah. You can run them using `yarn test`.

Currently there is no automated testing, which is not something that we're proud of.

In addition to what Prettier enforces, there are a few standards that we enforce in Booyah:

- Indentation: 2-character indents, using spaces.
- Case: Camel-case variables and class names. Class names start with capital letters
- Blank lines between functions and methods. Prettier will remove multiple blank lines.
- Private methods should start with an underscore. The same can be done with private variables.
- Documentation: Document classes and methods using multiline comments like `/** ... */`.

## Libraries

In additino to TypeScrip We also rely heavily on the following libraries:

- [Underscore.js](https://underscorejs.org/) to do functional-style coding.
- [EventEmitter3](https://github.com/primus/eventemitter3) for a fast events framework.

Of course, you'll probably want to use libraries for rendering and audio, among other things. To keep Booyah independant of a particilar game tools, those integrations are provided in separate libraries:

- [booyah-pixi](https://github.com/play-curious/booyah-pixi) integrates into [PixiJS](https://pixijs.com/) and [PixiJS Sound](https://github.com/pixijs/sound).
- More to come...

## Chips

_Chips_ are the basic building blocks of a Booyah project. Using an electronics metaphor, a chip goes through a lifecycle of activating (starting up), updating itself on regular intervals (ticks), and finally terminating (shutting down). It can repeat this cycle multiple times.

A chip is free to do anything during these steps. For example, a chip that shows text on the screen might add the text to the scene tree in the activation step, move it around across multiple tick steps, and finally remove it during the termination step. The termination can either happen because the chip requests it, or because its parent forces it to.

The basic rule of thumb is that anything a chip does during its "activation" step it should probably _undo_ during its "deactivation" step. For example, if a chip adds a graphical element to a scene tree during its activation, it should remove that element when it deactivates. In other words, a chip should clean up after itself. The same is usually the case for physics engines, large memory allocations, or open network connections. But it might not be the case for playing music, for example.

In Booyah, chips control the input, output, logic, and timing within the game. They are the building blocks of the game code. They are structured in hierarchies/trees, so that some top-level chips will control lower-level ones. In that way, they are _composable_- more complex chips are build out of less-complex ones. We'll come back to this in a minute.

## Lifecycle

All chips go through the same lifecycle:

- **Construction** - Like all objects, a chip has a constructor. Any options that describe how the chip should function should be specified in the constructor. **However, a chip shouldn't start "doing" anything yet, before it is activated**. It At this point, we call the chip _inactive_. For example, a chip that plays a sound effect might take the filename of the effect to play in its constructor, that it saves for later. But it should not start playing the sound effect at this point.
- **Activation** - The `activate()` function is called. Now's the time for the chip to start getting to work, including subscribing to events. If all the work can be done in just one step, the chip can call `teardown()` on itself at this point.
- **Ticking** - On subsequent frames, `tick()` is called. Therefore it can be called zero times, one time, or during the whole game. Once again, if the chip finishes its work, it can call `teardown()` on itself.
- **Paused** - Potentially, a chip might be paused, for example because the player hid the browser tab or is showing a settings screen. In this case, Booyah will call `pause()` on the chip to inform it that won't be calling `tick()` for a while. When the chip is "un-paused", `resume()` will be called before any new `tick()` calls.
- **Termination** - `terminate()` is the opposite of setup. The chip should remove any graphics, unsubscribe from any events (although those events subscribed to using `_subscribe()` will automatically be unsubscribed), etc. The chip could be torn down at anytime, either by itself, or by a parent chip. There is no way for a chip to "prevent" getting torn down. After teardown, the chip returns to an _inactive_ state - the same as it was after construction - ready to be activated and used again, or garbage collected.

## Hierarcy

Chips are structured into a hierarchy, with “parent” chips containing “child” chips. A child chip can only be activated by its parent, and cannot be active if its parent is not active as well. Therefore you if a chip is inactive, you can be sure that all of its descendants are as well. The same goes for pausing.

In Booyah, we use these structures for flow control. For example, a `Sequence` chip will run one child chip at a time, moving to the next once the previous terminates. A `Parallel` chip runs multiple chips at once, until all are complete. An `Alternative` chip runs multiple children until the once of them terminates, at which point it terminates the others. This is similar to how promises/futures are used in many programming languages to handle asynchronous tasks.

Finally, we offer a complete `StateMachine` implementation, in which each state corresponds to a child chip, and we can associate functions that are run to determine which chips are run after which other ones.

## Context

In order to avoid global variables or singletons, Booyah has a "context" mechanism for components or data that are shared among multiple chips, including those that are used by the whole game.

A context is a simple map of strings to data that parent chips provide to their children. Context can include other chips, configuratino variables, or anything else. By default, the context is passed down directly to children, but each chip in the hierarchy has the possibility to extend the context by adding new key-value pairs, or overloading previous ones.

For example, instead of a global variable for an "AudioManager” component, the root context can contain a key for `audioManager` that maps to the component that handles this task. A parent chip has the possiblity to replace the `audioManager` component for its descendents, but no way to replace that of its own parent.

Interestingly, this same context mechanism also enables us to link into other hierarchies such as scene trees. For example, a parent chip might create a scene tree, passing the root transform to its children. The child will create a new transform, add it to the one provided to it, and overwrite the context for its own children to point to the new transform it created. Rather than tying our framework to a particular rendering technology, the same framework can be used with a variety of rendering libraries, as well as with physics engines, networking, etc.

## Subclasses

All chips extend from an interface `Chip`, allowing for different implementations that can be made. However, to make it easier to create a chip, you probably want to extend an existing base class, either `ChipBase` for chips that have no children, or `Composite` for chips that do.

When subclassing `ChipBase`, override the template methods `_onActivate()` and `_onTick()` rather than `activate()` and `tick()`. This allows you to focus on the new code rather than the boilerplate work of checking if the chip is in the right state, emitting events, etc. Within the template methods, you can access the `_chipContext` and `_lastTickInfo` properties, rather than receiving them as arguments in the method call.

If your chip contains chip chips, extend `Composite` instead of `ChipBase`. Don't activate a child chip directly. Instead, call `_activateChildChip()` to activate it. The composite will automatically add it to the list of children and take care of sending along ticks. You can also give an attribute name to `_activateChildChip()` and the composite will store the chip under that name.

**What's the difference between `tick()` and `_onTick()`?**

You're free to override `tick()` if you want. But you need to call the base class as well, using `super.tick(...)`. This creates a lot of boilerplate, and is error-prone.

This is where the `_onTick()` method comes in. The default implementation of `tick()` will call `_onTick()`, so most of the time this is the correct choice.

The exception to this rule is if you don't want to do the default behavior of `tick()`. For example, if you are extending a `Composite` and you don't want it to update the child chips for some reason, or want to update them in a different order, you could override `tick()` to handle this logic.

## Communication

In general, parent chips should be able to control child chips by calling their methods directly.

However, child chips should _not_ call methods on their parent chips. This can lead to some nasty logic problems. Instead, it's generally better that child chips emit _events_ that are are picked up by their parents (or cousins, etc.)

Within a chip, use `emit(eventName: string, data?: any)` to emit an event that other chips can subscribe and react to. To get notified when other event sources send events, you can use `_subscribe()`

## Signals

Chips can be provided dynamic information from other chips using _signals_. Signals are represented by a name (string) and an optional mapping of string to data.

Chips are given an input signal when they are activated, and return an output signal when they terminate. This can be used for dynamic flow control. For example, a video element could terminate because the player watched it to the end, or because they pressed a skip button. By returning a "skip" signal when the button is pressed to terminate, the game can distinguish between the two cases.

`Sequence` sends the previous output signal as the input signal of the next chip. This way, subsequence chips can react to the previous chip's output.

## Common Chips

Booyah provides some chips for general use cases.

**Composites:**

- `Sequence` - A chip that runs one child chip after another. You can call `skip()` to move to the next chip in the sequence before waiting.
- `Parallel` - A chip that runs several chips in parallel. It waits until all its children are complete before terminating
- `StateMachine` - A state machine implementation, where states are represented as chips.
- `Alternative` - Executes its children until one of them terminates, then returns that chip's signal.

**Transitions:**

- `Forever` - A chip that runs forever. You can put it at the end of a sequence to keep it from terminating, for example.
- `Transitory` - A chip that terminates immediately with a given signal. You can use it as part of a state machine, or to ensure that the last step in a sequence provides a given output signal.
- `Wait` - Waits for a given amount of time, before terminating.
- `WaitForEvent` - Waits until a given event is delivered
- `Block` - Waits unil `done()` is called on it, then terminates with that signal.

**Coding:**

- `Lambda` - A chip that executes a callback, then terminates with the result.
- `Functional` - A way to write a chip in a functional style.

## Game loop

Booyah manages the game loop, aiming for 60 frames a second.

On each frame, the game loop calls `update()` on the root chip, and then renders the PIXI scene.

### Root chip

At the base of the chip hierarchy is the `rootEntity`, created by Booyah during the startup process. During the loading process this is set to the Loading Entity, and then it is set to a ParallelEntity containing the installed chips as well as the game state machine.

### Config

An chip's `config` is what is provided to it during the setup phase. It is a read-only object containing static information about the game, links to assets and important chips. Since it doesn't change for a given chip, it is provided to the chip only once, during setup. The base `Entity` class stores a reference to the config under `this.config`.

Perhaps the most commonly used property of `config` is `config.container`, a `PIXI.Container` of the parent chip. Entities will add graphics to this container during setup, and remove them during teardown.

The `rootConfig`, created by Booyah and provided to root chip, contains the following properties:

- `directives` - The configuration given to `booyah.go()`
- `app` - The PIXI.js application object.
- `app.renderer` - The PIXI renderer, useful for getting the size of the game through `app.renderer.width` and `app.renderer.height`.
- `app.loader` - The PIXI loader, contains all the image and video resources except those given to the preloader.
- `preloader` - A Resource loader used to bootstrap the rest of the loading process. It contains only the resources necessary to show the loading screen.
- `container` - The PIXI.Container in which we should put new graphical objects. At the root, this is the same as the PIXI stage. But other chips will change this reference to point to containers that they will put there. For example, a menu chip would create a container and overload this config option so that a child button chip would place its own graphics within the menu container.

You can alter the config in two ways.

1. Locally: To add to the config of child chips, you can use the 2nd argument to `ParallelEntity.addEntity(chip, config)`, or simply call `setup()` of child chips with an altered config.
2. Globally: add "chip installers" to the `entityInstallers` directive of `booyah.go()`. These functions are called before the game engine is started, and allow for adding new chips as children of the rootEntity and put links to themselves in the root config. For example, the music player `Jukebox` and `FxMachine` use this system, so that you can call `this.config.jukebox.changeMusic()`.

Since new chips are given access to the same config (copy by reference), it is important to not alter the config directly in an chip, as this could change things for all chips, in unexpected ways.

To see the other properties that are present in the default config, search `rootConfig` in `booyah.js`.

### Options

In contrast to `config`, the `options` are information provided to an chip at each frame, in the `update()` and `teardown()` methods. The options contain information specific to the frame itself:

- `playTime` - Total amount of time (in ms) the game has been running, but not paused
- `timeSinceStart` - Amount of time (in ms) since the chip has started. NOTE: This is currently only used correctly by the StateMachineEntity, and will later be changed to have each chip track the time it has run (see [issue #11](/drpepper/booyah/issues/11)).
- `timeSinceLastFrame` - Time (in ms) since the last frame has executed.
- `timeScale` - The fraction of time between frames over the expected time, so a value of `1` when the game is running at 60 FPS, or less if the game is running slowly. Provided by [deltaTime in PIXI](https://pixijs.download/dev/docs/PIXI.Ticker.html#deltaTime)
- `gameState` - "playing" or "paused". Currently, the game state machine will not be executed when the game is paused, but other chips will be, such as the menu and jukebox.

Typically, an chip does not need to manipulate the options for child chips.

### Transitions

A _transition_ is a mechanism for child chips to tell parent chips that they are ready to stop. Not all chips need to request transitions, but here are some examples of those that would:

- An chip playing a video, saying the video is done
- An chip that manages a level, saying that the level is over.
- An chip that only wants to execute once, saying that that work is done
- An chip that just waits, saying that the wait is over

All chips have a property `requestedTransition`, that is set to `null` in setup. To request a transition, an chip sets transition to something "truthy" (e.g. `true`, "next", etc.). An chip can provide additional information in the transition. To do so, it should return an object like `{ name: string, params: object }`, where the name provides the name of the transition and parameters is an optional set of extra information. This information is used in particular by StateMachine to decide what state to move to next.

### Signals

Besides the lifecycle we just described, chips can also receive _signals_ from their parent chip. This is done by calling `onSignal(name, data)`. Currently the only signals defined are `"play"` and `"pause"`, so that an chip can stop playing sound, for example. The idea of signals is to send them to all the child chips, in a top-down manner.

### Events

Another way for chips to communicate is through events. Events are sent using the [EventEmitter3](https://github.com/primus/eventemitter3) library, which is also used by PIXI. As a convenience, the base `Entity` class inherits from EventEmitter.

To broadcast events from within an chip, use the method `emit(event, ...)`. To listen to events from other event emitters, you can use the `_on(emitter, event, cb)` method. In addition to listening to the events, it will unsubscribe to the events on teardown (using `_off()`) and will call the provided function with `this` set to the chip instance.

In contrast to signals, events are not meant to be broadcast to all chips. Instead, they are a useful way for any chip to keep track of another, irregardless of their place within the chip hierarchy.

## Starting Booyah

The rest of the Booyah game engine is basically preloading the needed assets, starting the game, and running the root game chip at the correct framerate.

To start Booyah use the `go()` function. It accepts a bunch of options, called `directives` to distinguish them from the options used elsewhere. They are defined and documented (albeit quickly) at the top of booyah.js, at `DEFAULT_DIRECTIVES`.

All the directives are later available to chips as `this.config.directives`. In that way a developer can add in any new arbitrary directives they want.

Booyah does the loading in several stages. These are set as `gameState`:

- preloading - Loads the game splash screen and the assets needed to display the loading spinner.
- loadingFixed - Loads all the remaining assets defined in the directives, including audio, video, images, fonts, and text. The loaded assets are put onto the rootConfig. For example, the assets defined in `fxAssets` are put into the map `rootConfig.fxAudio`. The `LoadingEntity` is displayed at this point, with a progress bar.
- loadingVariable - If the game defined `extraLoaders`, they are called here. An extra loader must return a promise that is resolved when the loading is complete, or rejected if it encounters an error. Loaders can modify the root config to store the assets.
- ready - The game is ready to play. At this point, Booyah switches to a looping sequence of chips:
  - ReadyScene - wait for the player to hit play
  - A StateMachine, based on the information provided in "states" and "transitions" of the directives.
  - DoneScene - wait for the player to hit restart

The `go()` function returns a loading promise, the root chip, and the root config, although for normal use case these can be safely ignored.

## Controlling Booyah via the URL

You can do control certain aspects of Booyah in the URL. For example, you can start from a certain scene and mute the music and/or sound fx.

To do so, simply add parameters to the query string in the URL. For example: `http://localhost:8080/my-game/?mute=1&subtitles=0`

In URL parameters, the strings "false", "0", or "off" are all considered `false`. Everything else is considered `true`.

Here are the options:

- `mute` - if true, shut off music and sound fx
- `music` - have music at start?
- `fx` - have fx at start?
- `subtitles` - show subtitles at start?
- `scene` - name of the scene/state to start in
- `params` - params of the scene/state (in JSON)
- `progress` - the progress to set in the game state machine (in JSON)
