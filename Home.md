Welome to the Booyah wiki. The goal is to document how to make games with Booyah.


## Getting Started

Start by following the instructions in the Booyah README to initialize your projet directory and install dependencies.

## Folder structure

The folder structure for a Booyah game is the following:

* `index.html` - The HTML file containing the game. It has some template information (such as build time) that will be transformed by the gulp task "build". It has some social media information and analytics in it already, commented out by default.
* `game.css` - A single CSS file, that handles resizing the game window correctly.
* `package.json` - Used to install dependencies with NPM, and also to get information on the name of the game for the deployment task.
* `booyah/` - The Booyah engine is contained as a subdirectory rather than in `node_modules/`, to help in developing it quickly. When we initialize a new game, we bring in the example files stored in `booyah/project_files/` as a starting point.
* `src/` All the JS source files. By default, `game.js` is imported and run. 
* `images/` - All images files, as well as any spritesheet definitions.
* `audio/fx/` - Sound effect files, in MP3 format. 
* `audio/music/` - Music files, in MP3 format. Music and sound fx are treated slightly differently in Booyah.
* `fonts/` - Font assets in WOFF and WOFF2 formats. Fonts are loaded with CSS.
* `text/` - Text assets, in JSON format.
* `video/` - Video assets, in MP4 format.
* `build/` - A version of the game without modules, built with the Rollup tool through gulp.
* `dist/` - A minimized version of the game, created with gulp.

## Coding Standards

To save time dealing with coding standards, we use [Prettier](https://prettier.io/). It integrates nicely into Visual Studio Code, so that Prettier will reformat the code upon save.

In the same vein, we use [ESLint](https://eslint.org/) to catch certain coding errors.

Currently there is no automated testing, which is not something that we're proud of.

In addition to what Prettier enforces, there are a few standards that we enforce in Booyah:
* Indents: 2-character indents, using spaces.
* Case: Camel-case variables and class names.  Class names start with capital letters
* Blank lines between functions and methods. Prettier will remove multiple blank lines. 
* Private methods should start with an underscore. The same can be done with private variables.

## Libraries

We try to use the latest standard of ECMAScript to its full advantage, relying on Babel and core.js to make these features work for older browsers. 

We also rely heavily on the following libraries:
* [PIXI.js](https://www.pixijs.com/) for 2D graphics. It's awesome! 
* Howler.js
* Underscore.js
* FontObserver


## TODO

	coding standards
		ES6

		libraries - heavy use of underscore.js


	guide to different entities
		state machine


	how to 
		graphics
		fonts
		sound fx
		music
		JSON files
		events (_on)
		use the URL to skip to correct scenes
		package with gulp

  
