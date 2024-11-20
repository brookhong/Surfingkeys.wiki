# How to install
Go to Surfingkeys' Options (right click its icon in Chrome), enable Advanced mode and add/replace `settings.theme` with the one you want.  

The original style is at [master/src/content_scripts/ui/frontend.css](https://github.com/brookhong/Surfingkeys/blob/master/src/content_scripts/ui/frontend.css). 
 Feel free to add your own below!

# Themes

## [kanagawa](https://github.com/tylerwolf35/kanagawa-surfingkeys)
![Kanagawa Preview](https://raw.githubusercontent.com/tylerwolf35/kanagawa-surfingkeys/main/screenshot.png)
```css
settings.theme = `
.sk_theme {
	background: #1F1F28;
	color: #DCD7BA;
}
.sk_theme tbody {
	color: #98BB6C;
}
.sk_theme input {
	color: #D9DCE0;
}
.sk_theme .url {
	color: #76946;
}
.sk_theme .annotation {
	color: #957FB8;
}
.sk_theme .omnibar_highlight {
	color: #333;
	background: #DCD7BA;
}
.sk_theme #sk_omnibarSearchResult ul>li:nth-child(odd) {
	background: #2D4F67;
}
.sk_theme #sk_omnibarSearchResult ul>li.focused {
	background: #938AA9;
}`;
```

## Spacemacs
![Spacemacs theme preview](https://user-images.githubusercontent.com/6773039/61409824-e78fcd80-a897-11e9-8ebe-eb85b73b8291.png?v=4&s=100)

```css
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
.sk_theme #sk_omnibarSearchResult ul li:nth-child(odd) {
	background: #5d4d7a55;
}
.sk_theme #sk_omnibarSearchResult ul li.focused {
	background: #5d4d7aaa;
}
.sk_theme #sk_omnibarSearchResult .omnibar_folder {
	color: #a31db1;
}
`;
```

## [gruvbox (Dark)](https://github.com/tylerwolf35/gruvbox-surfingkeys)
![gruvbox-surfingkeys](https://user-images.githubusercontent.com/47761974/79020165-16488500-7b46-11ea-817a-b70e493adf1e.png)
```css
/* set theme */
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
.sk_theme #sk_omnibarSearchResult ul li:nth-child(odd) {
    background: #282828;
}
.sk_theme #sk_omnibarSearchResult ul li.focused {
    background: #d3869b;
}
#sk_status, #sk_find {
    font-size: 20pt;
}`;
```
## Solarized Dark
![Solarized Dark Preview](https://user-images.githubusercontent.com/32964025/79054697-ba6a2300-7c4f-11ea-8023-847d6d19da40.png)
```css
settings.theme = `
.sk_theme {
  font-family: Input Sans Condensed, Charcoal, sans-serif;
  font-size: 10pt;
  background: #002B36;
  color: #93A1A1;
}
.sk_theme input {
  color: #93A1A1;
}
.sk_theme .url {
  color: #268BD2;
}
.sk_theme .annotation {
  color: #93A1A1;
}
.sk_theme kbd {
  background: #EEE8D5;
  color: #111;
}
.sk_theme .omnibar_highlight {
  color: #CB4B16;
}
.sk_theme .omnibar_folder {
  color: #2AA198;
}
.sk_theme .omnibar_timestamp {
  color: #657B83;
}
.sk_theme .omnibar_visitcount {
  color: #B58900;
}
.sk_theme .prompt, .sk_theme .resultPage {
  color: #93A1A1;
}
.sk_theme .feature_name {
  color: #859900;
}
.sk_theme .separator {
  color: #859900;
}
.sk_theme #sk_omnibarSearchResult ul li:nth-child(odd) {
  background: #002F3B;
}
.sk_theme #sk_omnibarSearchResult ul li.focused {
  background: #083D4A;
}
#sk_status, #sk_find {
  font-size: 12pt;
}
#sk_keystroke {
  background: #002B36;
}
.expandRichHints span.annotation {
  color: #93A1A1;
}`;
```

# [Tomorrow-Night / Nord / Doom One / Monokai](https://github.com/Foldex/surfingkeys-config)
![tomorrow_omni](https://raw.githubusercontent.com/Foldex/surfingkeys-config/master/captures/tomorrow_omni.png)
![nord_omni](https://raw.githubusercontent.com/Foldex/surfingkeys-config/master/captures/nord_omni.png)
![doom_one](https://raw.githubusercontent.com/Foldex/surfingkeys-config/master/captures/doom_one_omni.png)
![monokai](https://raw.githubusercontent.com/Foldex/surfingkeys-config/master/captures/monokai_omni.png)

## [Zenbonse](https://github.com/thuanowa/dotfiles/blob/linux/surfingkeys.js)

![demo zenbonse](https://raw.githubusercontent.com/thuanowa/img/master/demo_zenbonse_surfingkeys_omnibar.png)

```css
settings.theme = `
.sk_theme {
  font-family: SauceCodePro Nerd Font, Consolas, Menlo, monospace;
  font-size: 10pt;
  background: #f0edec;
  color: #2c363c;
}
.sk_theme tbody {
  color: #f0edec;
}
.sk_theme input {
  color: #2c363c;
}
.sk_theme .url {
  color: #1d5573;
}
.sk_theme .annotation {
  color: #2c363c;
}
.sk_theme .omnibar_highlight {
  color: #88507d;
}
.sk_theme #sk_omnibarSearchResult ul li:nth-child(odd) {
  background: #f0edec;
}
.sk_theme #sk_omnibarSearchResult ul li.focused {
  background: #cbd9e3;
}
#sk_status,
#sk_find {
  font-size: 10pt;
}
`;
```

![demo zenbonse](https://raw.githubusercontent.com/thuanowa/img/master/demo_zenbonse_surfingkeys_hint.png)

```js
const hintsCss =
  "font-size: 10pt; font-family: SauceCodePro Nerd Font, Consolas, Menlo, monospace; border: 0px; color:#2c363c; background: initial; background-color: #f0edec;";

api.Hints.style(hintsCss);
api.Hints.style(hintsCss, "text");
```
## [Github light](https://github.com/thuanowa/dotfiles/blob/d12da4df0be91e5e86699c3d7bdb4c1ce043466f/surfingkeys.js)

![image](https://user-images.githubusercontent.com/40050527/198188578-28b2ed5a-d365-4b6c-be4d-c058286bf950.png)
![image](https://user-images.githubusercontent.com/40050527/198188618-0de0c670-df3a-471d-8def-bd60fd91e16c.png)


```js
const hintsCss =
  "font-size: 12pt; font-family: JetBrains Mono NL, Cascadia Code, SauceCodePro Nerd Font, Consolas, Menlo, monospace; border: 0px; color: #0366d6; background: initial; background-color: #ffffff";

api.Hints.style(hintsCss);
api.Hints.style(hintsCss, "text");

settings.theme = `
.sk_theme {
  font-family: JetBrains Mono NL, Cascadia Code, SauceCodePro Nerd Font, Consolas, Menlo, monospace;
  font-size: 10pt;
  background: #ffffff;
  color: #24292f;
}
.sk_theme tbody {
  color: #ffffff;
}
.sk_theme input {
  color: #24292f;
}
.sk_theme .url {
  color: #24292f;
}
.sk_theme .annotation {
  color: #24292f;
}
.sk_theme .omnibar_highlight {
  color: #24292f;
}
.sk_theme #sk_omnibarSearchResult ul li:nth-child(odd) {
  background: #ffffff;
}
.sk_theme #sk_omnibarSearchResult ul li.focused {
  background: #0598bc;
}
#sk_status,
#sk_find {
  font-size: 10pt;
}
`;
```

## [Rosé Pine](https://github.com/rose-pine/surfingkeys)

Source code: https://github.com/rose-pine/surfingkeys

### Rosé Pine

![rose_pine1](https://user-images.githubusercontent.com/40050527/215377284-80760f41-3d25-4d3b-a342-56f3c724abb9.png)
![rose_pine2](https://user-images.githubusercontent.com/40050527/215377287-f9bd9b85-98d0-4989-83cf-7dfda1b926f5.png)
![rose_pine3](https://user-images.githubusercontent.com/40050527/215377289-31ddd64e-938a-4756-861c-243571ef3411.png)
![rose_pine4](https://user-images.githubusercontent.com/40050527/215377292-8874360f-4fb6-43ef-bd13-d239a24055fa.png)
![rose_pine5](https://user-images.githubusercontent.com/40050527/215377294-d6363724-25d1-40fa-85de-40b824d3b9e8.png)
![rose_pine6](https://user-images.githubusercontent.com/40050527/215377295-f05b0272-cb33-4505-88c7-8688dbcccb22.png)
![rose_pine7](https://user-images.githubusercontent.com/40050527/215377298-81dd7403-6b8c-4f65-ae4c-480aae91271c.png)
![rose_pine8](https://user-images.githubusercontent.com/40050527/215377301-8b2cd384-4c01-4ddb-ac47-807da890552b.png)
![rose_pine9](https://user-images.githubusercontent.com/40050527/215377303-81ed2c7a-3cb1-4ac7-9552-3a8d64935101.png)
![rose_pine10](https://user-images.githubusercontent.com/40050527/215377306-d994f4f6-4c57-4b6d-9610-93d3f55fd8ad.png)
![rose_pine11](https://user-images.githubusercontent.com/40050527/215377307-2299fb8b-ed84-444d-8943-da0611a908c9.png)
![rose_pine12](https://user-images.githubusercontent.com/40050527/215377310-a1e05dd7-5a08-44d9-a443-0d46c0af29c2.png)

### Rosé Pine Moon

![rose_pine_moon_1](https://user-images.githubusercontent.com/40050527/215377345-b9a7072d-be33-4f8e-a441-4d9f1a541258.png)
![rose_pine_moon_2](https://user-images.githubusercontent.com/40050527/215377348-3664dcaf-09ce-4d35-a791-2a4b4898cc6c.png)
![rose_pine_moon_3](https://user-images.githubusercontent.com/40050527/215377355-2ce0a487-8724-433f-a352-081670f64d6f.png)
![rose_pine_moon_4](https://user-images.githubusercontent.com/40050527/215377357-01475b5b-222b-4442-898e-b9974f78506e.png)
![rose_pine_moon_5](https://user-images.githubusercontent.com/40050527/215377358-67a5797f-38ce-465f-adb8-df21c0281558.png)
![rose_pine_moon_6](https://user-images.githubusercontent.com/40050527/215377361-e2940fca-9faf-438e-9e3f-c1f90f48ad89.png)
![rose_pine_moon_7](https://user-images.githubusercontent.com/40050527/215377366-7375a1ab-33a7-4802-8ee3-f672b0bb6e4b.png)
![rose_pine_moon_8](https://user-images.githubusercontent.com/40050527/215377368-11172d41-80f2-439d-a356-2e5138d18066.png)
![rose_pine_moon_9](https://user-images.githubusercontent.com/40050527/215377369-ba1ffbd3-1af6-4655-a04e-7cd57364ae89.png)
![rose_pine_moon_10](https://user-images.githubusercontent.com/40050527/215377372-24d1d7f6-63b2-4a90-9c15-a3f10b956633.png)
![rose_pine_moon_11](https://user-images.githubusercontent.com/40050527/215377376-d88c5d3e-a6be-4a62-bd9e-7b54a9378546.png)
![rose_pine_moon_12](https://user-images.githubusercontent.com/40050527/215377378-1e865ff5-005f-405a-9089-7eb6795bcc61.png)

### Rosé Pine Dawn

![rose_pine_dawn_1](https://user-images.githubusercontent.com/40050527/215377314-45c1e284-25f7-4856-9ee3-ab99d2c90ffa.png)
![rose_pine_dawn_2](https://user-images.githubusercontent.com/40050527/215377315-5a9350b9-d752-4f18-b450-455b50f8f893.png)
![rose_pine_dawn_3](https://user-images.githubusercontent.com/40050527/215377317-4db632e8-2a18-4126-b6b4-448ccd12393f.png)
![rose_pine_dawn_4](https://user-images.githubusercontent.com/40050527/215377318-17a096b9-128a-465e-8a10-2a8280530fb8.png)
![rose_pine_dawn_5](https://user-images.githubusercontent.com/40050527/215377321-0bfe13ca-b625-44d2-92d0-5a42e5844c11.png)
![rose_pine_dawn_6](https://user-images.githubusercontent.com/40050527/215377324-e7cf89f4-66d9-49f3-a2e5-0310a8e72dd1.png)
![rose_pine_dawn_7](https://user-images.githubusercontent.com/40050527/215377326-1cfa4316-a0e7-423e-ac04-d7529792d1ff.png)
![rose_pine_dawn_8](https://user-images.githubusercontent.com/40050527/215377328-aec72ca1-05cd-4933-9071-e8cc33465d31.png)
![rose_pine_dawn_9](https://user-images.githubusercontent.com/40050527/215377332-35f50f8f-d5b5-4acd-b52e-907af0d5360e.png)
![rose_pine_dawn_10](https://user-images.githubusercontent.com/40050527/215377336-60616340-eec9-425f-8546-27dc73341897.png)
![rose_pine_dawn_11](https://user-images.githubusercontent.com/40050527/215377339-1ff73f50-59fd-49ab-8f8f-c4edd68ce9d6.png)
![rose_pine_dawn_12](https://user-images.githubusercontent.com/40050527/215377342-1d9417f7-c35d-485c-84cf-9ce0fc987866.png)

***
### Base on monokai:
omni:
<img width="1376" alt="image" src="https://github.com/brookhong/Surfingkeys/assets/504766/2575b628-a80d-4b6c-a837-5ac30147d6d3">
<img width="971" alt="image" src="https://github.com/brookhong/Surfingkeys/assets/504766/066593c3-3fb5-4cc3-9322-7d65d41182ef">

<img width="975" alt="image" src="https://github.com/brookhong/Surfingkeys/assets/504766/f905d0e0-15b1-4dfb-8f4b-ad50265fd106">


tabs:
<img width="457" alt="image" src="https://github.com/brookhong/Surfingkeys/assets/504766/445db61f-fadd-4f95-a6ba-9c15bed91932">
Hints:

<img width="1126" alt="image" src="https://github.com/brookhong/Surfingkeys/assets/504766/df709d47-6b5b-48ff-8ccb-1e38d4f963dd">

Visual Hints:
<img width="316" alt="image" src="https://github.com/brookhong/Surfingkeys/assets/504766/46913363-de11-4908-be84-3f154eff5c36">


<img width="325" alt="image" src="https://github.com/brookhong/Surfingkeys/assets/504766/05c39597-0399-4491-8ebe-eed2ad934b42">


code:
```javascript
api.Hints.style('border: solid 1px #3D3E3E; color:#F92660; background: initial; background-color: #272822; font-family: Maple Mono Freeze; box-shadow: 3px 3px 5px rgba(0, 0, 0, 0.8);');
api.Hints.style("border: solid 1px #3D3E3E !important; padding: 1px !important; color: #A6E22E !important; background: #272822 !important; font-family: Maple Mono Freeze !important; box-shadow: 3px 3px 5px rgba(0, 0, 0, 0.8) !important;", "text");
api.Visual.style('marks', 'background-color: #A6E22E99;');
api.Visual.style('cursor', 'background-color: #F92660;');


/* set theme */
settings.theme = `
.sk_theme {
    font-family: Maple Mono Freeze,Input Sans Condensed, Charcoal, sans-serif;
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
    color: #38971a;
}
.sk_theme .annotation {
    color: #b16286;
}

#sk_omnibar {
    width: 60%;
    left:20%;
    box-shadow: 0px 30px 50px rgba(0, 0, 0, 0.8);
}

.sk_omnibar_middle {
	top: 15%;
	border-radius: 10px;
}


.sk_theme .omnibar_highlight {
    color: #ebdbb2;
}
.sk_theme #sk_omnibarSearchResult ul li:nth-child(odd) {
    background: #282828;
}

.sk_theme #sk_omnibarSearchResult {
    max-height: 60vh;
    overflow: hidden;
    margin: 0rem 0rem;
}



#sk_omnibarSearchResult > ul {
	padding: 1.0em;
}

.sk_theme #sk_omnibarSearchResult ul li {
    margin-block: 0.5rem;
    padding-left: 0.4rem;
}

.sk_theme #sk_omnibarSearchResult ul li.focused {
	background: #181818;
	border-color: #181818;
	border-radius: 12px;
	position: relative;
	box-shadow: 1px 3px 5px rgba(0, 0, 0, 0.8);
}


#sk_omnibarSearchArea > input {
	display: inline-block;
	width: 100%;
	flex: 1;
	font-size: 20px;
	margin-bottom: 0;
	padding: 0px 0px 0px 0.5rem;
	background: transparent;
	border-style: none;
	outline: none;
	padding-left: 18px;
}


#sk_tabs {
	position: fixed;
	top: 0;
	left: 0;
    background-color: rgba(0, 0, 0, 0);
	overflow: auto;
	z-index: 2147483000;
    box-shadow: 0px 30px 50px rgba(0, 0, 0, 0.8);
	margin-left: 1rem;
	margin-top: 1.5rem;
    border: solid 1px #282828;
    border-radius: 15px;
    background-color: #282828; 
    padding-top: 10px;
    padding-bottom: 10px;

}

#sk_tabs div.sk_tab {
	vertical-align: bottom;
	justify-items: center;
	border-radius: 0px;
    background: #282828;
    //background: #181818 !important;

	margin: 0px; 
	box-shadow: 0px 0px 0px 0px rgba(245, 245, 0, 0.3); 
	box-shadow: 0px 0px 0px 0px rgba(0, 0, 0, 0.8) !important; 

	/* padding-top: 2px; */
	border-top: solid 0px black; 
	margin-block: 0rem;
}


#sk_tabs div.sk_tab:not(:has(.sk_tab_hint)) {
	background-color: #181818 !important;
	box-shadow: 1px 3px 5px rgba(0, 0, 0, 0.8) !important;
	border: 1px solid #181818;
	border-radius: 20px;
	position: relative;
	z-index: 1;
	margin-left: 1.8rem;
	padding-left: 0rem;
	margin-right: 0.7rem;
}


#sk_tabs div.sk_tab_title {
	display: inline-block;
	vertical-align: middle;
	font-size: 10pt;
	white-space: nowrap;
	text-overflow: ellipsis;
	overflow: hidden;
	padding-left: 5px;
	color: #ebdbb2;
}



#sk_tabs.vertical div.sk_tab_hint {
    position: inherit;
    left: 8pt;
    margin-top: 3px;
    border: solid 1px #3D3E3E; color:#F92660; background: initial; background-color: #272822; font-family: Maple Mono Freeze;
    box-shadow: 3px 3px 5px rgba(0, 0, 0, 0.8);
}

#sk_tabs.vertical div.sk_tab_wrap {
	display: inline-block;
	margin-left: 0pt;
	margin-top: 0px;
	padding-left: 15px;
}

#sk_tabs.vertical div.sk_tab_title {
	min-width: 100pt;
	max-width: 20vw;
}

#sk_usage, #sk_popup, #sk_editor {
	overflow: auto;
	position: fixed;
	width: 80%;
	max-height: 80%;
	top: 10%;
	left: 10%;
	text-align: left;
	box-shadow: 0px 30px 50px rgba(0, 0, 0, 0.8);
	z-index: 2147483298;
	padding: 1rem;
	border: 1px solid #282828;
	border-radius: 10px;
}

#sk_keystroke {
	padding: 6px;
	position: fixed;
	float: right;
	bottom: 0px;
	z-index: 2147483000;
	right: 0px;
	background: #282828;
	color: #fff;
	border: 1px solid #181818;
	border-radius: 10px;
	margin-bottom: 1rem;
	margin-right: 1rem;
	box-shadow: 0px 30px 50px rgba(0, 0, 0, 0.8);
}

#sk_status {
	position: fixed;
	/* top: 0; */
	bottom: 0;
	right: 39%;
	z-index: 2147483000;
	padding: 8px 8px 4px 8px;
	border-radius: 5px;
	border: 1px solid #282828;
	font-size: 12px;
	box-shadow: 0px 20px 40px 2px rgba(0, 0, 0, 1);
	/* margin-bottom: 1rem; */
	width: 20%;
	margin-bottom: 1rem;
}


#sk_omnibarSearchArea {
    border-bottom: 0px solid #282828;
}


#sk_omnibarSearchArea .resultPage {
	display: inline-block;
    font-size: 12pt;
    font-style: italic;
	width: auto;
}

#sk_omnibarSearchResult li div.url {
	font-weight: normal;
	white-space: nowrap;
	color: #aaa;
}

.sk_theme .omnibar_highlight {
	color: #11eb11;
	font-weight: bold;
}

.sk_theme .omnibar_folder {
	border: 1px solid #188888;
	border-radius: 5px;
	background: #188888;
	color: #aaa;
	box-shadow: 1px 1px 5px rgba(0, 8, 8, 1);
}
.sk_theme .omnibar_timestamp {
	background: #cc4b9c;
	border: 1px solid #cc4b9c;
	border-radius: 5px;
	color: #aaa;
	box-shadow: 1px 1px 5px rgb(0, 8, 8);
}
#sk_omnibarSearchResult li div.title {
	text-align: left;
	max-width: 100%;
	white-space: nowrap;
	overflow: auto;
}

.sk_theme .separator {
	color: #282828;
}

.sk_theme .prompt{
	color: #aaa;
	background-color: #181818;
	border-radius: 10px;
	padding-left: 22px;
	padding-right: 21px;
	/* padding: ; */
	font-weight: bold;
	box-shadow: 1px 3px 5px rgba(0, 0, 0, 0.8);
}



#sk_status, #sk_find {
	font-size: 10pt;
	font-weight: bold;
    text-align: center;
    padding-right: 8px;
}


#sk_status span[style*="border-right: 1px solid rgb(153, 153, 153);"] {
    display: none;
}

`;

```
