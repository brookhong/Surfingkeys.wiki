Due to [the refactoring](https://github.com/brookhong/Surfingkeys/issues/1542), there is some necessary update in your setting snippets, if you use APIs such as `map` / `mapkey` etc, which have been put under a global object `api` such as `api.map` / `api.mapkey`. For example, to use `mapkey`, we need code as below

    api.mapkey('<Ctrl-y>', 'Show me the money', function() {
        api.Front.showPopup('a well-known phrase uttered by characters in the 1996 film Jerry Maguire (Escape to close).');
    });

You could also add below code at the very beginning of your snippets, which will free you from changing your original snippets.

    const {
        aceVimMap,
        mapkey,
        imap,
        imapkey,
        getClickableElements,
        vmapkey,
        map,
        unmap,
        unmapAllExcept,
        vunmap,
        cmap,
        addSearchAlias,
        removeSearchAlias,
        tabOpenLink,
        readText,
        Clipboard,
        Front,
        Hints,
        Visual,
        RUNTIME
    } = api;

Of course, you could exclude the unwanted APIs by deleting corresponding lines.

Here is the [API doc](https://github.com/brookhong/Surfingkeys/blob/master/docs/API.md).

**Some other breaking changes:**

* `addSearchAliasX` was replaced with `addSearchAlias`.
* `Hints.numericHints = true;` was replaced with `Hints.setNumeric()`.
* `Hints.characters = "abcd";` was replaced with `Hints.setCharacters("abcd")`.
* `settings.blacklistPattern` was replaced with `settings.blocklistPattern`.
