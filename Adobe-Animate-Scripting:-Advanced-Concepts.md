[← **Scripting: Basics**](./Adobe-Animate-Scripting:-Symbol-Instances)

<hr/>
<br/>
<br/>

During development, your project is constantly being changed as you
adjust the position of keyframes, add and remove elements, tweak
animations, and rename libraries and symbols. 

It can be a inconvenient to always rewrite your code to make sure the
variables and values are consistent with the elements on your timeline. 
Fortunately, there are ways create references to objects and frames
directly from your code.

## Frame labels

Frame labels are what they sound like — labels for specific frames.
You can select any keyframe or blank keyframe, go to the <kbd>Properties</kbd>
panel, and under the <kbd>Frame</kbd> tab set the label name to anything
you like. Make sure that the type is set to `Name`.

<p align="center" >
	<figure align="center">
		<img src="images/properties-frame-label.png" alt="Properties panel, Frame tab"><br/>
		<figcaption>
			<small><b>Setting label "start" for a specific keyframe</b></small>
		</figcaption>
	</figure>
</p>

After this, you can reference this name on `gotoAndPlay()` and `gotoAndStop()`
functions.

```js
// Jump to which ever frame "start" is
this.gotoAndPlay('start') 
```

You can also move this labelled keyframe around in the timeline and it
will keep it's name, keeping the references to your code intact.

<br/>

## Symbol instances

Suppose you have two Movie Clip symbols: **Play_Button** and **Stop_Button**.
You want the buttons to control the playback of the creative.

You might think that the way to achieve this is to create action layers
inside each Symbol and use `this.addEventListener('click')` in them.
This will allow you to write a custom function that will run whenever
each button is clicked. **However**, you will not be able to play or plause
the main timeline as the actions inside each symbol only have access to
the timeline of that symbol.

The only way to implement this functionality is to create an action
layer in the main timeline and attach event listeners on each of the buttons
in this scope. You can do so by first creating an instance of your symbol.

Simply click the symbol in your stage, in the <kbd>Properties</kbd> panel, go to
<kbd>Object</kbd>, and type in any valid variable name in the <kbd>Instance</kbd> field.

<p align="center" >
	<figure align="center">
		<img src="images/properties-object-instance.png" alt="Poperties panel, object tab"><br/>
		<figcaption>
			<small><b>Setting "playButton" as the instance name of the "Play_Button" symbol</b></small>
		</figcaption>
	</figure>
</p>

In our example, we'll set the instances names as `playButton` and `stopButton`.
We can then attach event listeners on them both from the scope of the main timeline.

```js
var _this = this; // main timeline context now accessible using _this;

this.playButton.addEventListener('click', function () {
	// Play this timeline when play button is clicked
	_this.play();
});

this.stopButton.addEventListener('click', function () {
	// Stop this timeline when stop button is clicked
	_this.stop();
});
```