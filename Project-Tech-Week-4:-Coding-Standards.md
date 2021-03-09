## Eslint

Voor mijn linter heb ik gekozen om te gaan werken met _eslint_. Om dit toe te kunnen voegen aan mijn document heb ik een .json file aangemaakt die de _coding standards_ voor mijn linter aangeven. Hieronder zijn deze standards terug te vinden:

```json
{
	"env": {
		 "node": true,
		 "commonjs": true,
		 "es2021": true
	},
	"extends": "eslint:recommended",
	"parserOptions": {
		 "ecmaVersion": 12
	},
	"rules": {
		 "indent": [
			  "error",
			  "tab"
		 ],
		 "linebreak-style": [
			  "error",
			  "unix"
		 ],
		 "quotes": [
			  "error",
			  "backtick"
		 ],
		 "semi": [
			  "error",
			  "always"
		 ]
	}
}
```

## Editorconfig

Voor mijn formatter heb ik gekozen voor _editorconfig_, aangezien ik deze het prettigst vond werken. Hiervoor heb ik niet zoveel _coding standards_ opgesteld, aangezien ik het niet fijn vind als alles de hele tijd wordt aangepast. Hieronder zijn mijn standards terug te vinden:

```
root = true

[*]
indent_style = tab
indent_size = 3
```