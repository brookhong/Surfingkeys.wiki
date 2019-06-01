## Settings with key mappings like vimium

    map('u', 'e');
    mapkey('p', "Open the clipboard's URL in the current tab", function() {
        Front.getContentFromClipboard(function(response) {
            window.location.href = response.data;
        });
    });
    map('P', 'cc');
    map('gi', 'i');
    map('F', 'gf');
    map('gf', 'w');
    map('`', '\'');
    // save default key `t` to temp key `>_t`
    map('>_t', 't');
    // create a new key `t` for default key `on`
    map('t', 'on');
    // create a new key `o` for saved temp key `>_t`
    map('o', '>_t');
    map('H', 'S');
    map('L', 'D');
    map('gt', 'R');
    map('gT', 'E');
    map('K', 'R');
    map('J', 'E');

# Example of theme css
```
settings.theme= `
#sk_editor {
    height: 50% !important;
    background: #282828ab !important;
}
.ace_gutter {
    background: #3c3836 !important;
    color: #665c54 !important;
}
.ace_gutter-cell{
    background: #3c3836 ;
} 
.ace-chrome .ace_print-margin{
    background: #3c3836ab !important;
}
.ace_dialog {
    background: #3c3836 !important;
    color: #7c6f64 !important;
}
.ace_dialog-bottom {
    border-top: 1px solid #282828 !important;
}
.ace-chrome{
    color: #ebdbb2 !important;
}
.ace_cursor{
    color: #928374 !important;
}
.normal-mode .ace_cursor{
    background-color: #928374 !important;
    border: #928374 !important;
}
.ace_marker-layer .ace_selection {
    background: #458588 !important;
}
.sk_theme {
    background: #282a36;
    color: #f8f8f2;
}
.sk_theme tbody {
    color: #ff5555;
}
.sk_theme input {
    color: #ffb86c;
}
.sk_theme .url {
    color: #6272a4;
}
#sk_omnibarSearchResult>ul>li {
    background: #282a36;
}
#sk_omnibarSearchResult>ul>li:nth-child(odd) {
    background: #202030 !important;
}
.sk_theme .annotation {
    color: #6272a4;
}
.sk_theme .focused {
    background: #44475a !important;
}
.sk_theme kbd {
    background: #f8f8f2;
    color: #44475a;
}
.sk_theme .frame {
    background: #8178DE9E;
}
.sk_theme .omnibar_highlight {
    color: #8be9fd;
}
.sk_theme .omnibar_folder {
    color: #ff79c6;
}
.sk_theme .omnibar_timestamp {
    color: #bd93f9;
}
.sk_theme .omnibar_visitcount {
    color: #f1fa8c;
}
.sk_theme .prompt, .sk_theme .resultPage {
    color: #50fa7b;
}
.sk_theme .feature_name {
    color: #ff5555;
}
.sk_omnibar_middle #sk_omnibarSearchArea {
    border-bottom: 1px solid #282a36;
}
#sk_status {
    border: 1px solid #282a36;
}
#sk_richKeystroke {
    background: #282a36;
    box-shadow: 0px 2px 10px rgba(40, 42, 54, 0.8);
}
#sk_richKeystroke kbd>.candidates {
    color: #ff5555;
}
#sk_keystroke {
    background-color: #282a36;
    color: #f8f8f2;
}
kbd {
    border: solid 1px #f8f8f2;
    border-bottom-color: #f8f8f2;
    box-shadow: inset 0 -1px 0 #f8f8f2;
}
#sk_frame {
    border: 4px solid #ff5555;
    background: #8178DE9E;
    box-shadow: 0px 0px 10px #DA3C0DCC;
}
#sk_banner {
    border: 1px solid #282a36;
    background: rgb(68, 71, 90);
}
div.sk_tabs_bg {
    background: #f8f8f2;
}
div.sk_tab {
    background: -webkit-gradient(linear, left top, left bottom, color-stop(0%,#6272a4), color-stop(100%,#44475a));
}
div.sk_tab_title {
    color: #f8f8f2;
}
div.sk_tab_url {
    color: #8be9fd;
}
div.sk_tab_hint {
    background: -webkit-gradient(linear, left top, left bottom, color-stop(0%,#f1fa8c), color-stop(100%,#ffb86c));
    color: #282a36;
    border: solid 1px #282a36;
}
#sk_bubble {
    border: 1px solid #f8f8f2;
    color: #282a36;
    background-color: #f8f8f2;
}
#sk_bubble * {
    color: #282a36 !important;
}
div.sk_arrow[dir=down]>div:nth-of-type(1) {
    border-top: 12px solid #f8f8f2;
}
div.sk_arrow[dir=up]>div:nth-of-type(1) {
    border-bottom: 12px solid #f8f8f2;
}
div.sk_arrow[dir=down]>div:nth-of-type(2) {
    border-top: 10px solid #f8f8f2;
}
div.sk_arrow[dir=up]>div:nth-of-type(2) {
    border-bottom: 10px solid #f8f8f2;
}`
```
[thanks chaorace for share this sample](https://github.com/brookhong/Surfingkeys/issues/936#issuecomment-494894091)
