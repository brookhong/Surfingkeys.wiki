[![Stand With Ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/banner2-direct.svg)](https://standwithukraine.pp.ua)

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

# Example of ACE editor theming
```
settings.theme= `
:root {
    --theme-ace-bg:#282828ab; /*Note the fourth channel, this adds transparency*/
    --theme-ace-bg-accent:#3c3836;
    --theme-ace-fg:#ebdbb2;
    --theme-ace-fg-accent:#7c6f64;
    --theme-ace-cursor:#928374;
    --theme-ace-select:#458588;
}
#sk_editor {
    height: 50% !important; /*Remove this to restore the default editor size*/
    background: var(--theme-ace-bg) !important;
}
.ace_dialog-bottom{
    border-top: 1px solid var(--theme-ace-bg) !important;
}
.ace-chrome .ace_print-margin, .ace_gutter, .ace_gutter-cell, .ace_dialog{
    background: var(--theme-ace-bg-accent) !important;
}
.ace-chrome{
    color: var(--theme-ace-fg) !important;
}
.ace_gutter, .ace_dialog {
    color: var(--theme-ace-fg-accent) !important;
}
.ace_cursor{
    color: var(--theme-ace-cursor) !important;
}
.normal-mode .ace_cursor{
    background-color: var(--theme-ace-cursor) !important;
    border: var(--theme-ace-cursor) !important;
}
.ace_marker-layer .ace_selection {
    background: var(--theme-ace-select) !important;
} `
```
[thanks chaorace for share this sample](https://github.com/brookhong/Surfingkeys/issues/936#issuecomment-494894091)
