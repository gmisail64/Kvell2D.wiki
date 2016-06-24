Kvell2D has instances to all submodules, to eliminate the need to import or add every module. This means you only need one import, ```import kvell2D.Kvell2D;```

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
var graphic = Kvell2D.graphics.create(0, 0, Assets.images.image);
```

What exactly does this do? First, it initializes a variable called **graphic**. It is assigned to the value of **Kvell2D.graphics.create(0, 0, Assets.images.image)**. This function creates our graphic. (Make sure to import kha.Assets) The first argument, 0, is the x coordinate. The next argument, 0, is the y coordinate. Assets.images.image is our image. The final 'image' part of Assets.images.**image** is the name of the image. For example, **spaceship**.png would be Assets.images.**spaceship**. How can we draw this? Easy. Below that line, add:
```
add(graphic);
```
Done. If we build our application, we should see our image! 

