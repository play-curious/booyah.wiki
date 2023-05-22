Here we describe how to do achieve common things in Booyah, such as adding graphics, dealing with input, etc. 

## Graphics and video

### Add Sprites (static images)
 
First, load any graphics you may want to `graphicalAssets` in the go directives.

```javascript
booyah.go({
  graphicalAssets: [
    "images/dog.png"
  ], 
})
```

Then in an entity you can use these to create textures, sprites, animations, etc. And add them to the container. Don't forget to remove them on teardown!

```javascript
class MyEntity extends entity.Entity {
  _setup() {
    this.dog = new PIXI.Sprite(
      this.config.app.loader.resources["images/dog.png"].texture
    );
    this.config.container.addChild(this.dog);
  }

 _teardown() {
    this.config.container.removeChild(this.dog);
  }

  // ...
}
```

### Add Animations (spritesheets)

The easiest way to do animation in PIXI is to use spritesheets. [TexturePacker](https://www.codeandweb.com/texturepacker) works really well, though the advanced features require paying for a license.

When you export from Texture Packer, pick PIXI as the format and it will generate a JSON file. You can load this JSON file just like another image asset (in the `graphicalAssets` go directive).

Then, you can create a PIXI animated sprite like this:

```javascript
const textures = this.config.app.loader.resources["images/my-spritesheet.json"].textures;
const animatedSprite = new PIXI.extras.AnimatedSprite(textures);
```

### Add Video

WARNING: Video support kinda sucks across browsers. In addition to different formats, browsers implement features making it hard to play video reliably. We've found a solution that works most of the time, using the MP4 format and loading the video without sound. We then play the sound separately.

Also, we suggest [HandBrake](https://handbrake.fr/) for converting the video and reducing file sizes. 
 
To load a video, include it in the `videoAssets` go directive:

```javascript
booyah.go({
  videoAssets: [
    "myVideo.mp4"
  ], 
})
```

You can then use a `entity.VideoEntity` to show the video:

```javascript
new entity.VideoEntity("myVideo.mp4");
```

Or, to show a video along with sound and/or subtitles and a skip button, use a `narration.VideoScene`:
 
```javascript
new narration.VideoScene({ video: "myVideo.mp4", music: "myVideoSoundtrack" });
```

## Add fonts

Using fonts is fairly easy. Put the files in the `fonts` directory. 

Then reference them in the CSS, such as `game.css`. 

```css
@font-face {
  font-family: "Teko";
  font-style: normal;
  font-weight: 400;
  src: local("Teko Regular"), local("Teko-Regular"),
    url("fonts/teko-v8-latin-regular.woff2") format("woff2"),
    /* Chrome 26+, Opera 23+, Firefox 39+ */
      url("fonts/teko-v8-latin-regular.woff") format("woff"); /* Chrome 6+, Firefox 3.6+, IE 9+, Safari 5.1+ */
}  
```

Finally, add the fonts to the go directives. This will ensure the fonts load before the game starts.

```javascript
booyah.go({
  fontAssets: [
    "Teko"
  ], 
})
```

There are good tools online to download fonts and generate CSS. For Google fonts, try https://google-webfonts-helper.herokuapp.com 

## Audio

In Booyah, the difference between music and sound effects is that at most one music track is played at a time, whereas many sound effects can be played at once. Sound effects should therefore be fairly short. 

Currently, all audio files should be in MP3 format, though it wouldn't be hard to add support for multiple formats such as OGG.

### Playing music

To play music, first load the assets by adding them to the go directives. No directory or file extension in needed.

```javascript
booyah.go({
  musicAssets: [
    "my-music"
  ], 
})
```

Also, make sure the audio.Jukebox entity is installed on the root entity.

```javascript
booyah.go({
  entityInstallers: [
    audio.makeInstallJukebox({ volume: 1 }),
  ], 
})
```
  
Finally, within an entity you can change the music with: `this.config.jukebox.changeMusic("my-music");`

Or you can put the audio.MusicEntity within a sequence: `new audio.MusicEntity("my-music")`

### Playing sound effects

To play music, first load the assets by adding them to the go directives. No directory or file extension in needed.

```javascript
booyah.go({
  fxAssets: [
    "explosion"
  ], 
})
```

Also, make sure the audio.FxMachine entity is installed on the root entity.

```javascript
booyah.go({
  entityInstallers: [
    audio.installFxMachine,
  ], 
})
```
  
Finally, within an entity you can change the music with: `this.config.fxMachine.play("explosion");`

## Text assets (JSON and CSV)

For dialog, subtitles, and translated text, you can use JSON assets. These JSON assets can be created from CSV files.

### Loading JSON assets

Put the JSON under the `text` directory. Then load it in the go directives:

```javascript
booyah.go({
  jsonAssets: [
    "text/my_text.json"
  ], 
})
```

Then you can access the assets in the entity config, under `jsonAssets`. For example:

```javascript
this.config.jsonAssets["text/my_text.json"].myKey;
```

### Transforming CSV into JSON

Spreadsheets tools such Excel and Google Sheets are practical for editing game text. These tools can export the spreadsheets as CSV (comma-separated value) or TSV (tab-separated value) files. We have a gulp task that converts these TSV files into JSON.

To use them, first put your TSV files into a directory called `text_src`. Then, call gulp using `gulp convertTextToJson`. The results will be available in the `text` directory.

For this to work, the spreadsheet must have column headers, and a column called `ID`. The resulting JSON file will be an object containing a key for each ID. Each line will be a JSON object with a key corresponding to the column header, and its value as a string. 


## Sequencing your entities (controlling what happens when)

Entities provide a nice abstraction for setting up which game runs at what time. There are a few generic entities that do just this, and of course you can make your own to handle custom logic.

### ParallelEntity (run multiple entities at once)

To run several entities at once, use a ParallelEntity. 

```javascript
// Create a parallel entity
const myParallelEntity = new entity.ParallelEntity([entityA, entityB]);

// Add an entity later
myParallelEntity.addEntity(newEntity);

// Remove an entity 
myParallelEntity.removeEntity(newEntity);
```

By default, a ParallelEntity will teardown a child entity that requests a transition, but will not request a transition itself. To make it request a transition when all its children are complete, include the `autoTransition` option:

```javascript
// Create a parallel entity that requests a transition when the children are done
const myParallelEntity = new entity.ParallelEntity([entityA, entityB], { autoTransition: true });
```

ParallelEntity is also very useful as a base class, so you can build more complicated entities on top of it. For example:

```javascript
class MyEntity extends entity.ParallelEntity {
  _setup() {
    // Add a video entity
    // The base class will now automatically call setup(), update(), and teardown() on the video
    this.video = new entity.VideoEntity("my-video.mp4");
    this.addEntity(this.video);
  }

  _update() {
    // If the video is done, request a transition
    if(this.video.requestedTransition) this.requestedTransition = true;
  }
}
``` 

### EntitySequence (run one entity after another)

Another common pattern is to run one entity after another. When the last entity completes, the sequence will request the same transition as the last entity requested.

```javascript
// Create a entity sequence
const mySequence = new entity.EntitySequence([entityA, entityB]);
```

And perhaps you want the sequence to loop, so that the first entity runs again when the last has completed:

```javascript
// Create an (infinite) loop
const mySequence = new entity.EntitySequence([entityA, entityB], { loop: true });
```

#### Waiting / delay

Sequences get more interesting when you want something to happen after a certain time. The `entity.WaitingEntity` does just that. 

For example, you can have a play videos with a short delay in between: 

```javascript
// Play the 1st video, wait 2 seconds, then play the 2nd
const mySequence = new entity.EntitySequence([
  new entity.VideoEntity("my-video-1.mp4")
  new entity.WaitingEntity(2000), // delay in ms
  new entity.VideoEntity("my-video-2.mp4")
]);
```

#### Awaiting a player's action

You can also wait for something else to happen, such as the player clicking a button. The `entity.WaitForEvent` does this well. It subscribes to the given event and requests a transition when the event is delivered.

```javascript
class MyEntity extends entity.ParallelEntity {
   _setup() {
     // Create a button
     this.myButton = new PIXI.Sprite(
       this.config.app.loader.resources["images/button.png"].texture
     );
     this.myButton.interactive = true; // Without this the button won't receive any events!
     this.config.container.addChild(this.myButton);

     // Wait for the player to click a button, then play a video
     const mySequence = new entity.EntitySequence([
       new entity.WaitForEvent(
        this.myButton,
        "pointertap"
       ),
       new entity.VideoEntity("my-video.mp4")
     ]);
     this.addEntity(mySequence);
  }
}
```

You can also filter the events, or return some kind of custom transition, by passing a handler function. For example, imagine a "buttonPanel" that could send out events with a "button" set to "red" or "blue":

```javascript
     // ... in an entity's _setup() method

     // Play the video once the player clicks the blue button
     const mySequence = new entity.EntitySequence([
       new entity.WaitForEvent(
        this.buttonPanel,
        "pressed",
        button => button === "blue",
       ),
       new entity.VideoEntity("my-video.mp4")
     ]);
     this.addEntity(mySequence);

     // ...
```

### StateMachine (arbitrary order of events)

State machines are flexible and powerful abstractions for more complex flows. In Booyah, each "state" is an entity. You can specify which state to start on, which states to end on, and how to get from one to another. In addition, the state machine will keep track of which states the machine has gone through, as well as allow states to check and modify an arbitrary `progress` object. 

#### States

To create a state machine, start by defining the states (entities). They can be either entities, or functions that create new entities. If they are functions, they will only be evaluated once the state machine decides to start that state.

```javascript
const states = {
  // An entity
  "start": new MyEntity(), 
  
  // A function that can use params returned by the transition
  "middle": (params, stateMachine) => new MyEntity(params.something) 
};
```

Note that you can have multiple states that reuse the same entity class.

```javascript
const states = {
  // Each state is the same entity class, but constructed with different parameters
  "level1": new MyLevel("easy"), 
  "level2": new MyLevel("hard") 
};
```

#### Transitions

Next, define the transitions between the states. State machines take a "transition table", that explains which state to go to next. 

By default, the state machine will begin with the state "start" and stop on the state "end". But you can change this when creating the state machine object.

The easiest example is that of a simple sequence:

``` javascript
const transitions = {
 start: "video1",
 video1: "level1",
 // The "end" state does not have an entity associated with it. Instead, the state machine will request a transition
  level1: "end" 
}
```

You can also have a function decide what state to pick next. The choice can be done based on the name or the params of the transition:

``` javascript
const transitions = {
  start: "level1",
  // If the player got at least 10 points, go to the next level
  level1: (name, params) => {
    if(params.points >= 10) return "level2";
    else return "level1";
  }, 
  level2: "end" 
}
```

If the next transition should be picked based on the name of the requested transition, you can use embed another transition table:

``` javascript
const transitions = {
  start: "level1",
  // If the player won, go to the next level. Otherwise, repeat this level
  level1: entity.makeTransitionTable({ 
    win: "level2",
    lose: "level1",
  }),
  level2: "end" 
}
```

#### Creating the state machine

Finally, it's time to put the states and transitions together to create a state machine. You can also change the starting and ending states:

``` javascript
const stateMachine = new entity.StateMachine(states, transitions, {
  startingState: "level1"
});
```

### Games as state machines

In fact, games in Booyah are defined by a state machine. Each "scene" is simply a state/entity.

```javascript
const states = {
  start: new narration.VideoEntity("my-video.mp4"),
  level1: new Level("easy"),
  level2: new Level("hard"),
};

const transitions = { 
  start: "level1",
  level1: "level2",
  level2: "end"
};

booyah.go({
  states,
  transitions,

  // ...
});
```

A nice feature of Booyah is that you can start the game directly in a given state with given params. Simply put `scene` into the URL query string: like `http://localhost:8080/my-game/?scene=level3`. 

Params can be included too. You may have to encode the JSON using `encodeURIComponent()`.

As you change from state to state, Booyah will include a new link in the console logs, so you can return to that point later. Look for logs like: 

```
New game state: part2 {}
New game state link: http://localhost:8080/projects/play-curious/blockchain-battle/?scene=part2&params=%7B%7D&progress=%7B%7D
``` 

## Vectors, geometry, and other math stuff

Since Booyah uses PIXI for rendering, we re-use the `PIXI.Point` class for storing both 2D points and vectors.

For common math operations, check out the `geom.js` module. It contains the following:

* Pre-created vectors: `ZERO`, `ONE`
* Standard epsilon value
* Vector operations: add, subtract, multiply, divide, floor, round, min, max, average, magnitude, distance, clamp, clamp to a magnitude, ...
* LERP for scalaras, points, arrays, colors, angles, ...
* Movement with speed: scalars, points, angles, ...
* Angle operations: angle between angles, normalization, radian/degree conversion, ...
* Randomization: scalar, in rectangle, ...

## Tween

Booyah provides a tweening entity to automatically vary a value over a given time. By default it uses a linear easing (LERP) but you can also give it a more interesting easing function, such as "easing in" or "bounce". Check out `easing.js` which is based on https://github.com/AndrewRayCode/easing-utils. You can create and use your own easing function as well.

We can tween different data types (scalars, angles, colors, etc.) by setting a different interpolation function. See `tween.interpolation` for the current list. You can also write your own interpolation function to adapt to a custom data type. 

If you just need to tween a single value, use the `tween,Tween` class directly:

```javascript
// Imagine some data about a character: 
const character =  [
  // We want to tween this value
  power: 0,
  color: 0xffffff
];

// Go from the current value to 1000 over 5 seconds 
const powerTween = new tween.Tween({
  obj: character,
  property: "power",
  // @from isn't needed, we'll start from the current value 
  to: 1000,
  duration: 5000, // Time in ms 
});
this.addEntity(powerTween);

// Or use vary the color using an easing function
const colorTween = new tween.Tween({
  obj: character,
  property: "color",
  from: 0xff11ee, 
  to: 0x997722,
  duration: 5000, // Time in ms
  easing: easing.easeOutQuad,
  interpolate: tween.interpolation.color   
});
this.addEntity(colorTween);
```

If you want to create tweens for the same object at once, you can use the `tween.make()` helper function. It returns a ParallelEntity that coordinates the tweens. For example, we could rewrite the previous example like this:

```javascript
const combinedTween = tween.make(
  character,
  {
    power: {
      from: 0,
      to: 1000
    },
    color: {
      from: 0xff11ee, 
      to: 0x997722,
      easing: easing.easeOutQuad,
      interpolate: tween.interpolation.color   
    },
  },
  {
    duration: 5000
  }
)
this.addEntity(colorTween);
```

## Do more with entities

### Writing small entities

To avoid writing a lot of boilerplate to create a new entity class, Booyah provides some shortcuts.

The `entity.FunctionCallEntity` class will create an entity that will call a given function just once, during the setup phase, and then immediately request a transition:

```javascript
new entity.FunctionCallEntity(() => console.log("Hi, Mom!"));
```

Another shortcut is the `entity.FunctionalEntity` class, which allows you to overload each of the entity lifecycle functions, provided as a callback. Each of the functions is optional:

```javascript
new entity.FunctionalEntity({
  setup: (config, entity) => console.log("Setting up..."),
  update: (options, entity) => {
    console.log("Update. My config is ", entity.config);
    // You can set entity.requestedTransition here too
  },
  teardown: (options, entity) => console.log("Tearing down..."),
});
```

Note that the 2nd argument for each of these functions is the entity itself. This allows you to access the functional entity as `entity` without overloading `this`.

### Handling options in a constructor

In situations where a constructor will require more than 2 or 3 parameters, it can be a lot more clear to have the constructor take an object instead. To support this pattern, the `util.setupOptions()` function is helpful:

```javascript
class MyEntity extends Entity {
  constructor(options = {}) {
    super();

    util.setupOptions(this, options, {
      // You can provide a default value
      name: "Bill", 
      // This option does not have a default value, but an exception will be thrown if options.age is not provided
      age: util.REQUIRED_OPTION, 
    }

    console.log(this.name); // Prints "Bill" unless options.name was provided
  }

  // ...
}
```
