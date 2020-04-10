# How to install
Go to Surfingkeys' Options (right click its icon in Chrome), enable Advanced mode and add/replace `settings.theme` with the one you want.  

The original style is at [pages/frontend.css](https://github.com/brookhong/Surfingkeys/blob/master/pages/frontend.css). 
 Feel free to add your own below!

# Themes

## Spacemacs
![Spacemacs theme preview](https://user-images.githubusercontent.com/6773039/61409824-e78fcd80-a897-11e9-8ebe-eb85b73b8291.png?v=4&s=100)

	settings.theme = `
	.sk_theme {
		background: #100a14dd;
		color: #4f97d7;
	}
	.sk_theme tbody {
		color: #292d;
	}
	.sk_theme input {
		color: #d9dce0;
	}
	.sk_theme .url {
		color: #2d9574;
	}
	.sk_theme .annotation {
		color: #a31db1;
	}
	.sk_theme .omnibar_highlight {
		color: #333;
		background: #ffff00aa;
	}
	.sk_theme #sk_omnibarSearchResult ul>li:nth-child(odd) {
		background: #5d4d7a55;
	}
	.sk_theme #sk_omnibarSearchResult ul>li.focused {
		background: #5d4d7aaa;
	}
	.sk_theme #sk_omnibarSearchResult .omnibar_folder {
		color: #a31db1;
	}
	`;

## [gruvbox (Dark)](https://github.com/tylerwolf35/gruvbox-surfingkeys)
![gruvbox-surfingkeys](https://user-images.githubusercontent.com/47761974/79020165-16488500-7b46-11ea-817a-b70e493adf1e.png)
```
// set theme
settings.theme = `
.sk_theme {
    font-family: Input Sans Condensed, Charcoal, sans-serif;
    font-size: 10pt;
    background: #282828;
    color: #ebdbb2;
}
.sk_theme tbody {
    color: #b8bb26;
}
.sk_theme input {
    color: #d9dce0;
}
.sk_theme .url {
    color: #98971a;
}
.sk_theme .annotation {
    color: #b16286;
}
.sk_theme .omnibar_highlight {
    color: #ebdbb2;
}
.sk_theme #sk_omnibarSearchResult>ul>li:nth-child(odd) {
    background: #282828;
}
.sk_theme #sk_omnibarSearchResult>ul>li.focused {
    background: #d3869b;
}
#sk_status, #sk_find {
    font-size: 20pt;
}`;
```
***
