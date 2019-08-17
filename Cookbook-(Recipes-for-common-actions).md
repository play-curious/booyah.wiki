Here we describe how to do achieve common things in Booyah, such as adding graphics, dealing with input, etc. 

## Add graphics

First, load any graphics you may want to `graphicalAssets` in the go directives.

```javascript
booyah.go({
  graphicalAssets: [
    "images/dog.png", // ...
  ], // ...
})
```

Then in an entity you can use these to create textures, sprites, animations, etc. And add them to the container. Don't forget to remove them on teardown!

```javascript
class MyEntity extends entity.Entity {
  _setup() {
    this.dog = new PIXI.Sprite(
      this.config.app.loader.resources["images/dog.png"].texture,
    );
    this.config.container.addChild(this.dog);
  }

 _teardown() {
    this.config.container.removeChild(this.dog);
  }

  // ...
}
```



## TODO
    how to 
      graphics
      fonts
      sound fx
      music
      state machine
      sequence of entities
      JSON files
      events (_on)
      use the URL to skip to correct scenes
      package with gulp
      tween
      common vector operations

    util.setupOptions()

    use the URLs provided by the game state machine