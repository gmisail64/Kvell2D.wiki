## Text

Graphic and Text have a similar API. For more information, go read the Graphic article. In the **begin()** function, add these lines:

```
var text = Kvell2D.graphics.createText(0, 0, "Helloooo!", Assets.fonts.myFont);
add(text);
```

* 0 - x
* 0 - y
* "Helloooo!" - Text String
* Assets.fonts.myFont - Font