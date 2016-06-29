This page will basically hold how to do everything in Kvell2D. 

#Graphics

In this section, we will learn the basics of adding graphics.

##Main.hx
```
package;

import kvell2D.Kvell2D;
import kvell2D.Game;

class Main extends Game{

	public static function main() {
		Kvell2D.engine.start(new Main());
	}
	
	public override function begin(){
		Kvell2D.engine.setScene(new GameState());
	}

}
```

##GameState.hx

```
package;

import kvell2D.Scene;

class GameState extends Scene{
	
	public function new(){
		super();
	}
	
	public override function begin(){
		
		super.begin();
	}
	
	public override function update(){
		super.update();
	}
	
}
```

If we build this application, ```node Kha/make <platform> --run```, you will see a blank window. Now we can add a graphic.

To do this, we will first need to open up our GameState class. In the ```begin```, before super.begin(), we can draw our graphic. Let's create the graphic.

```
var graphic = new Graphic(0, 0, Assets.images.image);
```

What exactly does this do? First, it initializes a variable called **graphic**. This is assigned to a new Graphic. (Make sure to import kha.Assets and kvell2D.Graphic) The first argument, 0, is the x coordinate. The next argument, 0, is the y coordinate. Assets.images.image is our image. The final 'image' part of Assets.images.**image** is the name of the image. For example, **spaceship**.png would be Assets.images.**spaceship**. How can we draw this? Easy. Below that line, add:
```
add(graphic);
```
Done. If we build our application, we should see our image! 

# Text

To add text, we need to first import kvell2D.Text.
In our begin function, lets add two lines.

```
var text = new Text(0, 0, "hello", Assets.fonts.myfont);
add(text);
```

The first 2 0's are the X and Y coordinates. The "hello" string is the text. The next argument is the font (myfont being the name of your font) As usual, add() renders the text.

