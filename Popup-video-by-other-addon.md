For example: [Foxy Gestures](https://addons.mozilla.org/zh-TW/firefox/addon/foxy-gestures/)
```
chrome.runtime.sendMessage('PopupVideoWebExt@ettoolong', {
    action: 'launchVideo',
    url: data.element.linkHref
});
```