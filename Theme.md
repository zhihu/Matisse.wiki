## Built-in Themes
There are two built-in themes:
- Zhihu (light blue theme)
- Dracula (dark theme)

Use either theme invoking `theme(@StyleRes int themeId)` while launching Matisse:
```java
Matisse.from(MainActivity.this)
    ...
    .theme(R.style.Matisse_Zhihu | R.style.Matisse_Dracula)
    .forResult(REQUEST_CODE_CHOOSE);
```

## Custom Theme
Derive a custom theme from the two built-in themes or even their parent theme. You can customize looks of Matisse.

These are attributes you can modify:
- colorPrimary: branding color for the app bar
- colorPrimaryDark: darker variant for the status bar
- toolbar: toolbar style
- album.title.color: album title's color in the album dropdown list
- album.count.color: album image count's color in the album dropdown list 
- album.selected: selected album title's color in the app bar
- album.placeholder
- album.emptyView: drawable of the empty view for images
- album.emptyView.color: text color of the empty view for images
- item.placeholder: placeholder color or drawable of the image grid
- page.bg: background color or drawable of the Activity
- bottomToolbar.bg: background color or drawable of the bottom toolbar
- bottomToolbar.preview.color: preview button text's color on the bottom toolbar
- bottomToolbar.apply.color: apply button text's color on the bottom toolbar
- listPopupWindowStyle: style of the album list's dropdown
- capture.color: text color of the capture grid which may appear on the top