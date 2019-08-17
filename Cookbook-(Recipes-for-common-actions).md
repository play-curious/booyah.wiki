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

### Waiting / delay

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

### Awaiting a player's action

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


## TODO
    how to 
      sequence of entities - waiting, block for event
      state machine
      JSON files
      events (_on)
      use the URL to skip to correct scenes
      package with gulp
      tween
      common vector operations

    util.setupOptions()

    use the URLs provided by the game state machine