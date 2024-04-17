## How to Update to v3.x

MWDK v3 uses webpack 5 and express to host the dev kit locally. As before, a widget must implement a `webpack.config.js` with specific configurations required for it to compile, as well as the requisite script entries in the `package.json`.

MWDK v3 also uses Node v16.

### Changes to package.json

The dev kit must be listed as a dependency (NOT a dev dependency!):

```
"dependencies": {
    "materia-widget-development-kit": "3.0.0"
  },
```

The `scripts` section must implement the following:

```
 "scripts": {
    "start": "mwdk-start",
    "build": "mwdk-build-prod",
    "build-dev": "mwdk-build-dev"
  },
```

### Changes to webpack.config.js

The `entries` section has been modified. Now, entry indexes are simplified to `player`, `creator`, and `scoreScreen` respectively. Including guide files is no longer required. For example, this is the `entries` object for Enigma:

Previously:
```
const entries = {
	'creator.js': [
		path.join(__dirname, 'src', 'modules/creator.coffee'),
		path.join(__dirname, 'src', 'controllers/creator.coffee'),
		path.join(__dirname, 'src', 'directives/enter.coffee'),
		path.join(__dirname, 'src', 'directives/focus.coffee')
	],
	'player.js': [
		path.join(__dirname, 'src', 'modules/player.coffee'),
		path.join(__dirname, 'src', 'directives/scroll.coffee'),
		path.join(__dirname, 'src', 'controllers/player.coffee')
	],
	'creator.css': [
		path.join(__dirname, 'src', 'creator.html'),
		path.join(__dirname, 'src', 'creator.scss')
	],
	'player.css': [
		path.join(__dirname, 'src', 'player.html'),
		path.join(__dirname, 'src', 'player.scss')
	],
	'guides/guideStyles.css': [
		path.join(__dirname, 'src', '_guides', 'guideStyles.scss')
	],
	'guides/player.temp.html': [
		path.join(__dirname, 'src', '_guides', 'player.md')
	],
	'guides/creator.temp.html': [
		path.join(__dirname, 'src', '_guides', 'creator.md')
	]
}
```

With MWDK3.x: 
```
const entries = {
	'player': [
		path.join(srcPath, 'player.html'),
		path.join(srcPath, 'modules/player.coffee'),
		path.join(srcPath, 'directives/scroll.coffee'),
		path.join(srcPath, 'controllers/player.coffee'),
		path.join(srcPath, 'player.scss')
	],
	'creator': [
		path.join(srcPath, 'creator.html'),
		path.join(srcPath, 'modules/creator.coffee'),
		path.join(srcPath, 'controllers/creator.coffee'),
		path.join(srcPath, 'directives/enter.coffee'),
		path.join(srcPath, 'directives/focus.coffee'),
		path.join(srcPath, 'creator.scss'),
	]
}
```

### Github workflows

The GitHub workflows, if present, will need to be updated with newer versions of certain actions.

`node-version` references:
```
node-version: [12.x] => node-version: [18.13.0]
```

`actions/checkout` references:
```
actions/checkout@v2 => actions/checkout@v5
```

`actions/setup-node` references:
```
actions/setup-node@v1 => actions/setup-node@v3
```

For convenience, the current variations of both files are available on the [GitHub Actions](https://github.com/ucfopen/Materia-Widget-Dev-Kit/wiki/Github-Actions) page of the wiki.

