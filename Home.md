Welome to the Booyah wiki. The goal is to document how to make games with Booyah.


## Getting Started

Start by following the instructions in the Booyah README to initialize your projet directory and install dependencies.

### Folder structure

The folder structure for a Booyah game is the following:

* `index.html` - The HTML file containing the game. It has some template information (such as build time) that will be transformed by the gulp task "build". It has some social media information and analytics in it already, commented out by default.
* `game.css` - A single CSS file, that handles resizing the game window correctly.
* `package.json` - Used to install dependencies with NPM, and also to get information on the name of the game for the deployment task.
* `booyah/` - The Booyah engine is contained as a subdirectory rather than in `node_modules/`, to help in developing it quickly. 
* `src/` All the JS source files. By default, `game.js` is imported and run. 
* `images/` - All images files, as well as any spritesheet definitions.
* `audio/fx/` - Sound effect files, in MP3 format. 
* `audio/music/` - Music files, in MP3 format. Music and sound fx are treated slightly differently in Booyah.
* `fonts/` - Font assets in WOFF and WOFF2 formats. Fonts are loaded with CSS.
* `text/` - Text assets, in JSON format.
* `video/` - Video assets, in MP4 format.
* `build/` - A version of the game without modules, built with the Rollup tool through gulp.
* `dist/` - A minimized version of the game, created with gulp.
 
## TODO

	installation
		folder structure
		booyah as subdirectory

	guide to different entities
		state machine

	coding standards
		ES6
		prettier
		lines between methods
		private methods with _
		libraries - heavy use of underscore.js

	how to 
		graphics
		fonts
		sound fx
		music
		JSON files
		events (_on)
		use the URL to skip to correct scenes
		package with gulp

  
