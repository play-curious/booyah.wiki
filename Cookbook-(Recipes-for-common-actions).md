Here we describe how to do achieve common things in Booyah, such as adding graphics, dealing with input, etc. 

## Add graphics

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

## TODO
    how to 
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