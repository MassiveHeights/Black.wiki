
# BLACK
**A Free, Cross-Platform 2D Game Engine.**

## Introduction

Welcome to Black Engine.

Black Engine is a highly optimized 2D framework for desktop, mobile games and applications.

This introduction covers the core concepts of Black Engine and is intended to give an overview to the scripts and the most important features. All descriptions are quite brief but there are links to more thorough documentation.

Black Engine is designed with a clear philosophy of simplicity. It is a turn-key production platform, but Black Engine does not try to provide all-encompassing solutions for everything. Instead, we believe the job of Black is to empower you, the game creator, with simple, strong tools that allows you to realize your unique vision.

If you are an experienced developer, Black Engine core concepts may be pretty straightforward to understand, but please take the time to read this overview carefully — ​some of our concepts are, even though simple, different from what you might initially expect.

Thank you for choosing our engine. Good luck!
☻ Massive Heights team.

## Installing

Before you start writing any code, create a folder for your project, and launch a webserver in the project's root directory. If you aren't running a webserver, Black won't work.
Next, you need to install Black. There are two ways to do it: the simple way, with Git or with Gulp and Node.

Installing Black simple way

The version used for this introduction is v1.0.0 and you can find black-es5.js file on Black release page for v1.0.0. Or you can get the latest version from [Black main release page](https://github.com/MassiveHeights/Black).

This one file is all you need to use Black. You can ignore all the other files in the repository: you don't need them.

Next, create a basic HTML page, and use a

 ```html
   <script src=""></script>
 ```

 tag to link the black-es5.js file that you've just downloaded. The script tag's src should be relative to your root directory where your webserver is running. Your script tag might look something like this:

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

Now you can start working with Black!

#### Installing Black with GIT

//TODO

## Loading assets

### Load image

Before you can make a sprite display an image, you need to convert an ordinary image file into a  texture. To keep everything working fast and efficiently under the hood, Black uses a assets manager to store and reference all the textures your sprites will need.

First step :

Declare AssetManager and path to your assets.

```javascript
   var assets = AssetManager.default;
   assets.defaultPath = '/examples/assets/';
```
Second step :
Now we must specify the texture .

```javascript
  assets.enqueueImage('rect', 'rect.png');
```
Third  step :
Load all textures in AssetManager
```javascript
  this.assets.on('complete', this.onAssetsLoaddedCallback, this);
  assets.loadQueue();

  // ...

  onAssetsLoaddedCallback(m) {
    // All assets are ready to use
  }
```
  Congratulations you load image in assets manager;  

#### Load Sound
//TODO

#### Load JSON
//TODO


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
If  want change the transparency sprite, you must use property `alpha`,
 opacity sprite edited in the interval from 0 to 1;

```javascript
this.sprite.alpha = 0.4; // 40%
```
## Game Objects

Game objects are simple objects, are usually equipped with visual or audible representation. They can also be equipped with  through script components. Game objects are thus a separate thing from sprites, or sounds in that they are containers for these different type of components.

## Components
Component based engine design was originally pioneered in order to avoid annoying class hierarchies that inheritance introduces. The idea is to package all functionality of game objects into separate objects. A single game object is just a collection of the components, as so the components of a game object define it’s behavior, appearance and functionality.


## Message Passing

Components communicate with each other and other systems through message passing. Components also respond to a set of predefined messages that alter them or trigger specific actions. You send messages to hide graphics, play sounds or nudge physics objects. The engine also uses messages to notify components of events, for instance when physics shapes collide.

The message passing mechanism needs a recipient for each sent message, any two components in your app or game to send messages to each other.

See the Message passing documentation for an in depth explanation of how message passing works.

## Texture Atlases
An atlas is a set of separate images that are compiled into a larger sheet for performance and memory reasons. You can store still images or flip-book animated series of images. Atlases are used by Sprite and emmiter components to share graphics resources. See the Atlas documentation for more information.

### Load Atlass

```javascript
  this.assets = AssetManager.default;
   this.assets.defaultPath = '/examples/assets/';

   // Preload some images
   this.assets.enqueueAtlas('atlas', 'atlas.png', 'atlas.json');

   // Pass on load complete handler and this for correct context
   this.assets.on('complete', this.onAssetsLoaddedCallback, this);
   this.assets.loadQueue();

   onAssetsLoaddedCallback()
   {
     // Your Code
   }
```
## Input
Input binding files define how the game should interpret hardware input (mouse, keyboard, and  touchscreen). The file bind hardware input to high level input actions like "fire" and "move". In script components that listens to input you are then able to script the actions the game or app should take given certain input. See the Input documentation for details.

## Collision Detection


## Understanding Bounds


## Math Helpers

Black Engine implements all basic mathematical methods such as:
random between, clamp, lerp, PI, DEG2RAD and etc.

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
More detail descriptions you can find here.

## Particle System

Emmiter are very useful for creating nice visual effects, particularly in games. you can use them to create snow, rain or falling leaves. Black Engine contains a powerful particle effects that allows you to build and tweak effects while you run them real time in your game. Emmiter documentation gives you the details on how that works.

```javascript
class MyGame extends GameObject {
  constructor() {
    super();
    // Create own asset manager
    this.assets = AssetManager.default;
    this.assets.defaultPath = '/examples/assets/';
    // Preload some images
    this.assets.enqueueAtlas('img-atlas', 'atlas.png', 'atlas.json');
    // Pass on load complete handler and this for correct context
    this.assets.on('complete', this.onAssetsLoadded, this);
    this.assets.loadQueue();
  }

  onAssetsLoadded() {
    let mr = new MRComponent(960, 640);
    this.view = new GameObject();
    this.view.addComponent(mr);
    this.addChild(this.view);

    // Add background sprite
    let bg = new Sprite('blueprint-landscape');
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
    //this.emitter.rotation += 0.1;
    this.emitter.rotation = -Math.PI / 2;
  }
}
```

## Tweening

A tween  is a concept that allows you to change the values of the properties of an object in a smooth way. You just tell it which properties you want to change, which final values should they have when the tween finishes running, and how long should this take, and the tweening engine will take care of finding the intermediate values from the starting to the ending point.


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
Tweens documentation gives you the details on how that works.

## Custom Components
