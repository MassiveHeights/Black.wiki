
# BLACK
**A Free, Cross-Platform 2D Game Engine.**

## Introduction

Welcome to the Black Engine.
Black Engine is a highly optimized 2D framework for desktop, mobile games and applications.
This introduction covers the core concepts of the Black Engine and intended to give an overview to the scripts and the most important features of it. All of the descriptions are quite brief but you can find the links for more detail documentation below.
Black Engine was designed on a clear philosophy of simplicity. In spite of fact that this is a turn-key production platform, Black Engine does not try to provide all-encompassing solutions for everything. Vice versa, we believe that the main task of Black is empowering you, as a game creator, with simple but strong tools which will allow you realize your personal unique vision.
If you are an experienced developer Black Engine core concepts will be quite easy for understanding, but we strongly recommend you to take a minute and read this overview carefully because despite the simplicity of some of our conceptions, they can differ from what you might expect initially.
Thank you for choosing our engine. Good luck! ☻ Massive Heights team.

## Installing
Before you starting to write any code, create a folder for your project, and launch a webserver in the project's root directory. If you aren't running a webserver, Black won't work. The next step is installing Black and there are two ways to do it. The simple one is to do it with Git or with Gulp and Node.

Installing Black in a simple way:

The version used for this introduction is v1.0.0, you can find black-es5.js file on Black release page for v1.0.0. Or you can get the latest version from Black main release page.
This file is all you need to use Black. You can freely ignore another files in the repository.
Then create a basic HTML page, and use a

 ```html
   <script src=""></script>
 ```
tag to link the black-es5.js file that you have just downloaded. The script tag's src should be relative to your root directory where your webserver is running. Your script tag might look something like this:

```html
  <script src="black-es5.js"></script>
```
Next, create a basic HTML page

```html
<!doctype html>
<html>
<head>
  <meta charset="utf-8">
  <title>Hello World</title>
</head>
  <script src="black-es5.js"></script>
<body>
  <script type="text/javascript">
  // Your code goes here
  </script>
</body>
```
Black constructor have three arguments `container name`, `Root Class` and `Render Type`. Supported renderers are CANVAS, DOM and WebGL (WIP);

Lets take a look at next basic example:

```javascript
class MyGame extends GameObject {
  constructor() {
    super();
  }
  // this method will be called automatically
  onAdded() {    
  }
}

var black = new Black('container', MyGame, 'canvas');
black.start()
```
So, now you can start working with Black!

#### Installing Black with GIT

## Loading assets

#### Load image
Before you show up a sprite you need to convert an image file into a texture. To keep everything working effectively and fast Black uses an assets manager which is store and reference on all the textures your sprites need.
Step one:
Declare AssetManager and path to your assets.

```javascript
   var assets = AssetManager.default;
   assets.defaultPath = '/examples/assets/';
```
Step two: Now we should specify the texture.
```javascript
  assets.enqueueImage('rect', 'rect.png');
```
Step three: Load all textures in AssetManager
```javascript
  this.assets.on('complete', this.onAssetsLoaddedCallback, this);
  assets.loadQueue();

  onAssetsLoaddedCallback(m) {
    // All assets are ready to use
  }
```
Congratulations you’ve loaded the image in assets manager;

#### Load Sound
We should specify the sound .

```javascript
  assets.enqueueSound('mainTheme', '/mainTheme.ogg');
```
  Congratulations you load sound in assets manager;  

#### Load JSON
 We must specify the JSON .

```javascript
  assets.enqueueJson('TypeJson', '/type.json');
```
Congratulations you’ve loaded JSON in assets manager;

## Creating and displaying a Sprite
```javascript
this.sprite = new Sprite('rect'); // Create new Sprite instance
this.addChild(this); // Add sprite to the scene
```
## Sprite Transformations
#### Move sprite
```javascript
    this.sprite.x = 100; // set x-coord
    this.sprite.y = 100; // set y-coord
    this.sprite.rotation = Math.PI; // set rootation in radians
```
#### Opacity sprite
If you want to change the transparency of sprite, you need to use property alpha, the opacity of sprite can be changed in the interval from 0 to 1

```javascript
this.sprite.alpha = 0.4; // 40%
```
## Game Objects
Game objects are simple objects. They usually equipped with visual or audible representation. Also they can be equipped with script components. Thus, game objects are differ from sprites or sounds because they are containers for these different types of components.

```javascript
  var someGameObject = new GameObject(); // declared new Game Object
```
Look at the Game objects documentation for more information.

## Components
Component based engine design was originally pioneered in order to avoid annoying class hierarchies which introduces inheritance. The idea is in packaging the functionality of game objects into separate objects. A single game object it's just a set of components. The components of a game object define it’s behavior, appearance and functionality.

```javascript
this.view = new GameObject();
this.view.addChild(new Sprite('bp'));

this.sprite = new Sprite('rect');
this.sprite.x = 960 / 2;
this.sprite.y = 640 / 2;
this.view.addChild(this.sprite);

this.view.addComponent(new FPSComponent());
```
## Message Passing
Components communicate with each-other and another systems through message passing. Also, components respond to a set of predefined messages which change them or trigger specific actions. You can send messages to hide graphics, play sounds or nudge physics objects. Moreover, the engine uses messages to notify components of events, for example when physics shapes collide.
The message passing mechanism needs a recipient for every sent message. To send messages to each other you need any of two components in your app or game.

```javascript
class MyGame extends GameObject {
  constructor() {
    super();

    this.name = 'root';
  }

  onAdded() {
    var someGameObject_1 = new GameObject();
    someGameObject_1.name = 'someGameObject_1';
    this.addChild(someGameObject_1);

    var someGameObject_2 = new GameObject();
    someGameObject_2.name = 'someGameObject_2';
    someGameObject_1.addChild(someGameObject_2);

    this.on('noop', this.onNoop, undefined);
    someGameObject_1.on('noop', this.onNoop, this);

    someGameObject_1.sendMessage('~noop', 'Hey!');
  }

  onNoop(msg, text) {
    console.log('message received:', text, 'sender: ', msg.sender.name, 'receiver: ', msg.target.name);
  }
}

// Create and start engine
var black = new Black('container', MyGame, 'canvas');
black.start();
```
Look at the Message passing documentation for more detail instruction of how message passing works.

## Texture Atlases
The atlas is a set of separate images which are compiled into a larger sheet to increase the productivity and memory. You can keep fixed images or flip-book animated series of them. Atlases are used by Sprite and emmiter components for sharing graphics resources. Look at the Atlas documentation for more information

### Load Atlass

```javascript
  this.assets = AssetManager.default;
   this.assets.defaultPath = '/examples/assets/';
   this.assets.enqueueAtlas('atlas', 'atlas.png', 'atlas.json');   // Preload some images
   this.assets.on('complete', this.onAssetsLoaddedCallback, this);   // Pass on load complete handler and this for correct context
   this.assets.loadQueue();

   onAssetsLoaddedCallback()
   {
     // Your Code
   }
```
## Input
Input binding files define how the game should interpret a hardware input (mouse, keyboard and touchscreen). The file binds the hardware input with high level input actions like "fire" and "move". In script components that listen to input you can script the actions, which the game or app should take in case of a certain input. You can look at the Input documentation for details.

```javascript
createSrite(){
  var rect = new Sprite('rect');
  rect.addComponent(new InputComponent());
  rect.on('pointerUp', this.onUp, this);
}
onUp() {
 console.log('up');
}
```
## Math Helpers
Black Engine implements all of the basic mathematical methods such as: random between, clamp, lerp, PI, DEG2RAD and etc.

```javascript
  var a = 5, b = 1, t = 20;
  var resultLerp = Math.lerp(a, b, t);
```

```javascript
  var sprite = new Sprite('rect');
  sprite.rotation = Math.PI2;
```

```javascript
var min = 1, max = 10;
var randomNumber = Math.randomBetween(min,max);
```
See the Math documentation for details.

## Particle System
Emmiter is very useful for creating pleasant visual effects, particularly in games. You can use them to create snow, rain or falling leaves. Black Engine contains a powerful particle effect that allows you to build and tweak the effects while you run them in real time in your game. Emmiter documentation can give you the details on how it works.

```javascript
class MyGame extends GameObject {
  constructor() {
    super();
    this.assets = AssetManager.default;    // Create own asset manager
    this.assets.defaultPath = '/examples/assets/';
    this.assets.enqueueAtlas('img-atlas', 'atlas.png', 'atlas.json');  // Preload some images
    this.assets.on('complete', this.onAssetsLoadded, this);// Pass on load complete handler and this for correct context
    this.assets.loadQueue();
  }

  onAssetsLoadded() {
    this.view = new GameObject();
    this.addChild(this.view);
    let bg = new Sprite('blueprint-landscape');    // Add background sprite
    this.view.addChild(bg);

    let tHeart = AssetManager.default.getTexture('heart');
    let e = new Emitter();
    e.emitCount = new FloatScatter(3);
    e.emitDelay = new FloatScatter(0);
    e.emitInterval = new FloatScatter(1/200);
    e.emitNumRepeats = new FloatScatter(Infinity);
    e.textures = [tHeart];

    e.x = 960 / 2;
    e.y = 640 / 2;
    e.space = this.view;
    e.addInitializer(new Life(new FloatScatter(1.15)));

    e.addAction(new ScaleOverLife(new FloatScatter(1, 0, Ease.backIn)));
    e.addAction(new Acceleration(new VectorScatter(-800, -800, 800, 800)));
    e.addAction(new RotationOverLife(new FloatScatter(0, -Math.PI * 2, Ease.backInOut)));

    this.view.addChild(e);
    this.emitter = e;
    this.emitter = e;
  }

  onPostUpdate(dt) {
    if (!this.emitter)
      return;

    let p = this.view.globalToLocal(Input.pointerPosition);
    let dx = p.x - this.emitter.x;
    let dy = p.y - this.emitter.y;

    let t = Black.instance.uptime * 5;
		let x = 13 * Math.sin(t) + Math.random();
		let y = 13 * Math.cos(t) + Math.random();

    this.emitter.x = (x * 12) + 480;
    this.emitter.y = (y * 12) + 320;
    this.emitter.rotation = -Math.PI / 2;
  }
}
```
## Tweening
A tween is a concept which allows you to change the values of the properties of an object in a smooth way. You should just tell it which properties you want to change and which final values they should have when the tween will finish running, and how long should this take, and the tweening engine will take care of finding the intermediate values from starting to the ending of a point.

```javascript
var view = new GameObject();

addChild(view);

var bg = new Sprite('bp');
view.addChild(bg);

sprite1 = new Sprite('rect');
sprite1.x = 880;
sprite1.y = 320;

sprite1.scaleX = 1.25;
sprite1.scaleY = 1.25;

view.addChild(sprite1);

var t1 = sprite1.addComponent(new Tween({ x: 480 }, 2));
var t2 = sprite1.addComponent(new Tween({ rotation: 2 * Math.PI }, 4, { delay: 2 }));
```
Tween documentation can give you more details on how it works.
## Custom Components
Black Engine does not attempt to provide a comprehensive solution for everything and to solve some problems you have to write your own custom components.

```javascript
class FPSComponent extends Component  {
  constructor() {
    super();
    this.txtFPS = null;
  }

  onAdded(){
    this.txtFPS = new TextField('FPS: 0');
    this.txtFPS.x = 0;
    this.txtFPS.y = 0;
    this.gameObject.addChild(this.txtFPS);
  }

  onRemoved(){
  }

  onUpdate(){
    this.txtFPS.text = 'FPS: ' + Black.instance.FPS;
  }
}

```
Custom Components documentation will give you details on how it works.
