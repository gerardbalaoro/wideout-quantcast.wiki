ActionScript is a programming language that allows you to add complex
logic and functionality to Adobe Animate creatives — from loading dynamic data,
adding playback controls, and adding interactivity like mouse hover, clicks, or key press.

> Check out the official **[Adobe Animate User Guide](https://helpx.adobe.com/animate/using/actionscript.html)**.

For this documentation, you are expected to be already familiar with Adobe Animate
and have a programming background or at least be able to understand basic programming syntax.

## Using the actions panel

To get started, create a layer with keyframe or a blank keyframe on your timeline.
The position of the keyframe will determine when the code or action will execute.

<p align="center">
	<figure align="center">
		<img src="images/new-actions-layer.png" alt="New Actions Layer"><br/>
		<figcaption align="center">
			<small><b>New layer named 'Actions' with keyframe on frame 1.</b><br/>
			The script inside this keyframe will run in the beginning.</small>
		</figcaption>
	</figure>
</p>

<br/>

Press <kbd>F9</kbd> or right click the keyframe and select actions to open the panel.

<p align="center" >
	<figure align="center">
		<img src="images/actions-panel-editor.png" alt="Actions Panel Editor"><br/>
		<figcaption>
			<small><b>Code editor in the Actions Panel</b></small>
		</figcaption>
	</figure>
</p>

There are 2 ways to add actions in your project, you can either click <kbd>Add using wizard</kbd>
and use presets built in Animate, or write your own code. We will not explore the code wizard
in this document as there is a more detailed explanation in the [Adobe Animate User Guide](https://helpx.adobe.com/animate/using/actionscript.html).

**Now let's write some code :fire: .**

<br/><hr/><br/>

## Understanding scope and context

Before we start, we need to understand scope. **Scope is basically the context in which
our code or action runs in.** By default, all actions in a layer runs in the context of 
the timeline in which the layer is in. This means that the scope of that action contains
all the symbols, objects, and frames in that timeline.

In our example above, the actions will have access to the main timeline of our project.
If you create a layer with actions inside a Symbol (MovieClip, Graphic, or Button),
it will only have access to the timeline of that specific Symbol.
The timelime context can be accessed using the `this` object.

> The `this` object is a just a variable containing the current timeline the action resides in.

<br/>

## Starting and stopping playback

To start or stop the timeline playback. Use `play()` and `stop()`.

```js
this.stop() // will stop playback at the current frame
this.play() // will start or resume playback at the current frame
```

Remember that if the code is in a layer in the main timeline, it will affect only the main timeline.
But if the layer is inside a Movie Clip, it will only affect the timeline of that Movie Clip.
The code will also only run in that specific frame, so if `this.stop()` is in frame 36, the creative
will stop at frame 36.

<br/>

## Jumping to a specific frame

Sometimes, we want to jump to a specific frame such as when we want to loop a creative.
To do that use `gotoAndPlay(frameNumber)` or `gotoAndStop(frameNumber)`.

Since Adobe Animate uses EaselJS to run animations, all timelines start at frame 0.
So remember to always deduct 1 to the frame you want to jump to.

```js
this.gotoAndStop(25) // will jump to frame 24 and stop playing
this.gotoAndPlay(25) // will jump to frame 24 and continue playing from there
```

<br/>

## Adding mouse interaction 

To add events to the current timeline, use `addEventListener(eventName, handler)`.
The handler should be a function which contains the code that will run when
the event happens.

```js
this.addEventListener('click', function () {
  // When the creative or Symbol is clicked,
  // quantcast.com will open in a new tab
  window.open('https://quantcast.com', '_blank');
});
```

It is usually recommended that all `addEventListener` function calls be
executed in the first frame, so the interactivity is enabled from the 
beginning of the animation.

You can also listen for other mouse events, such as:

- **`click`** — Occurs when element is clicked
- **`dblclick`** — Occurs when element is double-clicked
- **`mouseover`** — Occurs when mouse is currently over an element
- **`mouseout`** — Occurs when mouse leaves an element's bounds
- **`mouseenter`** — Occurs when mouse enters an element's bounds

> For `mouseover` events, Animate requires that this code must be
> excecuted first: `stage.enableMouseOver()`.

**What if we want to jump to a specific frame on mouse events?**
Logically, we should be able to do this.

```js
stage.enableMouseOver();
this.addEventListener('mouseover', function () {
  // When user hovers over the creative or Symbol,
  // go back to frame 1 and replay the creative
  this.gotoAndPlay(0); // THIS WILL NOT WORK
});
```

**Spoiler alert. The code above does not work :cry: .** 
This is because you can't use the `this` keyword inside a function.

> You can use `this` inside functions actually, but it will not refer to context of the timeline.
> To explain, we'd have to go through complicated programming concepts so just trust me.

**So what do we do?**
There's a work around, we can pass in the current context to a
temporary variable that we can use inside the function.

```js
var _this = this; 
// Now the context of the timeline is accessible using `_this`.
// The variable can be named anything, it can contain alphanumeric character and underscores,
// as long as it doesn't start with a number or contain spaces.

stage.enableMouseOver();
this.addEventListener('mouseover', function () {
  // When user hovers over the creative or Symbol,
  // go back to frame 1 and replay the creative
  _this.gotoAndPlay(0); // THIS WORKS NOW!!!
});
```

<br/>
<br/>
<hr/>


[→ **Scripting: Advanced Concepts**](./Adobe-Animate-Scripting:-Advanced-Concepts)