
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
  var black = new Black('container', Game, 'dom');
  black.start();
  </script>
</body>
```
Black constructor have three arguments "ID, Root Class, Render", render  support CANVAS, WEBGL and DOM;

**CANVAS**
```javascript
  var black = new Black('container', Game, 'canvas');
```
**DOM**
```javascript
  var black = new Black('container', Game, 'dom');
```
**WEBGL**
```javascript
  var black = new Black('container', Game, 'webGL');
```
Now you can start working with Black!

Installing Black with GIT

//TODO

## Loading assets

#### Load image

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
  assets.loadQueue();
```
  Congratulations you load image in assets manager;  

#### Load Sound
//TODO

#### Load JSON
//TODO


## Displaying a Sprite
For work with image black has a special class **Sprite**,
but first we must Preload images in AssetManager:

```javascript
var assets = AssetManager.default;
assets.defaultPath = '/examples/assets/';
// Preload some images
assets.enqueueImage('rect', 'rect.png');
// Pass on load complete handler and for correct context
assets.loadQueue();
```

Okey now we declare sprite :

```javascript
var sprite = new Sprite('rect');
//set position x,y
sprite.x = 200;
sprite.y = 0;
//set alpha sprite
sprite.alpha = 0.7;
//set anchor sprite
sprite.alignPivot();
```
Congratulations you load sprite;  


## Sprite Transformations


## Game Object Theory


## Components


## Message Passing


## Texture Atlases


## Input


## Collision Detection


## Understanding Bounds


## Math Helpers


## Particle System


## Tweening


## Custom Components
