kvell2D.util holds all utility classes, or classes that are not necessary to the engine, but are still useful to save time.

## FPS

To add an fps counter, you only need to add one line in your begin() function.

```
add(new FPS(Assets.fonts.myFont));
```

This will render an FPS counter at (0, 0)