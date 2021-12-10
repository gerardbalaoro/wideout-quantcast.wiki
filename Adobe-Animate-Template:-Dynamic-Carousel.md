Dynamic carousel pulls the carousel from a JSON file either locally hosted or on a CDN.
The usual setup during development is bundling the dynamic data (JSON and carousel images)
with each creative unit before sending them to the client to upload to their CDN.

To start, download and open the
<a href="../../raw/develop/templates/Carousel_Dynamic_Template.zip" download>Dynamic Carousel Template</a>.

You should also download and install [Teseve](./Tools#Teseve) to preview
your HTML files as the creatives will not work when opened directly.

<br/>

## Preparing the files

To get started, these are the important folders you need to copy to your project.

- **`data`** - This contains all dynamically loaded data (JSON and carousel images)
- **`fonts`** - This contains all dynamically loaded fonts to be used in the carousel if there are any

The data folder needs to be the same for all creative sizes of the same campaign and set.
You can remove the fonts folder for units that don't have a dynamic text (only images are shown)
but you would need to edit the actions code.

Inside the data folder, rename the file **`campaign.json`** to the campaign name
for this creative. Make sure to keep the **`.json`** at the end. This is really
not necessary but done to easily distinguish JSON files for specific campaigns.

Take all the product images you need to show in the carousel. Make sure that they
are the same dimensions are high quality enough to be used in larger creatives as
the data.

<br/>

## Writing the JSON file

The next step is to prepare the JSON file. It has two parts, the configuration
and the products. The description for each node are:

- **`quantToChoose`** - Must be a positive number. The JSON file can contain as many products
as you want, this limits the number of items that will be displayed in the carousel.
- **`staticDuration`** - Must be a positive number. This determines how many milliseconds each
product will stay visible before moving on to the next.
- **`loops`** - Must be a positive number or zero. This determines how many times the autoplay
animation of the carousel will repeat. A value of 0 will make the carousel play once. A value of 1 will make the carousel play twice.
- **`products`** - An array that contains each product that can be shown in the carousel.

The other nodes that are not mentioned here do not serve any function and only kept as
the JSON file is based on the one previously provided by Quantcast.

### Adding products

The **`products`** node is an array that contains JSON objects that describe a product, it follows the structure:

```json
{
  "title": "Product title",
  "des": "Product description",
  "image": "data/product_image.jpg"
}
```

If your carousel does not have a description, you can safely remove that line. To add more products, simply add a new object in the array separated by comma. Make sure the last item does not have a comma.

```jsonc
"products": [
  {
	"title": "Low impact. Colorful, minimalist styles that flow with intention.",
	"des": "Try it: every day, yoga, dog walking, extreme brunching.", /* Note the comma */
	"image": "data/thirdlove_muse.jpg" /* No comma after last item */
  }, /* Note the comma */
  {
	"title": "Medium impact. Engineered, sculpted seamless compression.",
	"des": "Try it: cross-training, meet-up workouts, long weekend-ing.",
	"image": "data/thirdlove_flex.jpg"
  } /* No comma after last item */
]
```

<br/>

## Importing the template

There are 3 layers from the template that you need to copy to your main timeline: **Carousel_Area**, **Carousel_Navigation**, and **Carousel_Actions**.

<p align="center" >
	<figure align="center">
		<img src="images/carousel-dynamic-layers.png" alt="Dynamic carousel layers"><br/>
		<figcaption>
			<small><b>Dynamic carousel layers</b></small>
		</figcaption>
	</figure>
</p>

The **Carousel_Actions** layer contains two keyframes with the following labels.

- **`carousel_load`** — This must be placed in the first frame as it is reponsible
for loading all dynamic data (JSON, images, and fonts), adding items to the carousel,
and setting up the carousel in general. This also prevents the creative from
playing until all resources are loaded successfully.
- **`carousel_play`** - This can be placed in any frame after **`carousel_load`**.
This begins the carousel autoplay.

The **Carousel_Navigation** layer contains the dots with the user can hover over
to manually switch the carousel items. You may safely hide this layer if not needed.

The **Carousel_Area** layer contains the actual carousel. You will not be able to
see what it looks like in Animate, but there's a gray image and placeholder text
that you can use as a guide to see where things will end up.

:exclamation: When making edits, make sure to not change the labels and instance
names of the symbols.

<br/>

## Configuring the carousel

Before doing anything else, click the **`carousel_load`** frame in the **Carousel_Actions** layer
and open the Actions panel through the context menu or by pressing <kbd>F9</kbd>. You should
be greeted with the editor looking like the image below.

<p align="center" >
	<figure align="center">
		<img src="images/carousel-dynamic-code-settings.png" alt="carousel_load action"><br/>
		<figcaption>
			<small><b>carousel_load action</b></small>
		</figcaption>
	</figure>
</p>

The important parts to note are the **`json`** and **`settings`** variables.
Most of the code have annotations and comments that can help you understand what they do.

:exclamation: Be sure to change the value of the **`json`** variable to the path
or URL you're going to use. Since our JSON file is inside the data folder the
code value should be `data/[your-campaign-name].json`.

For the settings, the **`repeats`**, **`maxItems`**, and **`activeItemDuration`**
correspond to the following nodes from the JSON file respectively: **`loops`**, 
**`quantToChoose`**, and **`staticDuration`**. If you have set them in the JSON file,
you don't have to update it here since the values in JSON file will have priority.

The rest of the settings are annotated and self explanatory, some even provide
options on which values to put in.

<br/>

## Editing the navigation dots

You can edit the **Carousel_Dots** symbol in the **Carousel_Navigation** layer to
make general edits on **all** the dots such as resizing or moving. 

**TIP:** When moving the dots, you can use the cross "+" on the center of the object
to as an alignment guide.

Don't worry if the number of dots doesn't match the number of items you set.
Those are just placeholders meant as a guide. Dots are created on the fly based on the 
number of items in the carousel.

To edit the style of an individual dot, double click the symbol again, then double click it again
to enter the **Carousel_Dot** symbol. There you will only see 2 frames, one named "normal" then
the other named "active". It is important to not update these labels. You can change the color
and shape of the dots. The first ("normal") frame is the default style. The second ("active") 
frame is what it looks like when the item is selected or when you hover over the dot. 
**Note that editing one dot will update them all**.

<br/>

> In the top most layer of the symbols, there are guide layers that
> tell you what to go in that timeline. For example, **`DO_NOT_EDIT_HERE`** means you
> probably shouldn't modify anything there and double click the symbol again.
>  **`TRANSFORM_ONLY`** means that you're only allowed to resize, rotate, and move the elements.

<br/>

:exclamation: If you changed the size and shape of the dot, make sure to update the **`dotHeight`**
and **`dotWidth`** in the **`settings`** variable in the **`carousel_load`** actions. Not doing so
will mess up the positioning and alignment of the dots. But in most cases, you only need to update
the colors.

<br/>

## Editing the carousel items

You can edit the **Carousel_Container** symbol in the **Carousel_Area** layer to
make general edits on **all** the dots such as resizing or positioning.

To make changes in the image position and size, text style, or animation, double
click twice to enter the **`Carousel_Item`** symbol. Here, you're free to edit
the animation keyframes and tweens.

<p align="center" >
	<figure align="center">
		<img src="images/carousel-dynamic-item-layers.png" alt="Carousel_Item timeline"><br/>
		<figcaption>
			<small><b>Carousel_Item timeline</b></small>
		</figcaption>
	</figure>
</p>

When editing the animation, make sure that the keyframe labels in the Actions layer
correspond to the state of the item.
- The **`enter_start`** frame should be positioned at initial state of the enter 
animation or before the item becomes visible.
- The **`enter_end`** frame should be positioned after the enter animation when t
he item is finally visible. 
- The **`leave_start`** frame should be positioned at where the item begins to exit or leave.
- The **`leave_end`** frame should be positioned after the exit animation.

Make sure to leave the first few frames (1-10) untouched or at least they should show
the "active" state of the item when it's visible. This is done to make animate show
the item in the correct place while editing in the main timeline.

### Editing carousel image

You may also edit the position and scale of the image. 

From the **Carousel_Item** symbol (where you edit the animation),
go inside the **Image_Container** symbol (the gray box). Here, you
may add a mask for the image in case you want to crop it. If not,
double click the box again to go inside the **Carousel_Image** symbol
in the **`DO_NOT_EDIT_HERE`** layer. Here you can reposition and resize
the image container.

By the default, the image would be resized to fit in the box. If you
wish to change this, head back over to the **`carousel_load`** actions,
and under the **`settings`** variable, change the value of the **`imageSize`**
property. You choose different options:
- **fit** — Fit the image within the gray box
- **fill** — Fill the gray box with the image, this may cause the image to overflow
outside the gray box in which you should add a mask in the **Image_Container** symbol
to crop the image.
- **stretch** — Stretch the image to fill the gray box

### Editing carousel text

To add, remove, or edit text fields. Simply double click and enter the **Text_Container** symbol.
Here, you'll find layers that each contain a text object. Clicking any of them and
going to the <kbd>Properties</kbd> panel, inside the <kbd>Object</kbd> tab, you'll find that the type
is set to **Dynamic Text**. This is done so we can change the content at runtime. Also note
that the text objects have an instance name which makes it easier to reference in the code.

<p align="center" >
	<figure align="center">
		<img src="images/properties-object-dynamic-text.png" alt="Dynamic text object with an instance name of "title""><br/>
		<figcaption>
			<small><b>Dynamic text object with an instance name of "title"</b></small>
		</figcaption>
	</figure>
</p>

The instance name can be any valid variable name but to make things easier, we usually
use the same name as the node name in the JSON file.

```jsonc
"products": [
  { 
	/* This is the node name --> */ "title": "Product 1",
	"image": "data/product_1.jpg"
  }
]
```

After setting up the dynamic text objects and adding instance names, we need to tell the "pull"
the value from the JSON file and put it in the text object. We can do that by going back to 
the **`carousel_load`** actions, going to around line 160 or using <kbd>Ctrl</kbd> / 
<kbd>Command</kbd> + <kbd>F</kbd> to searh for the line containing `this.addItem`

The code section should look like this.

```js
/** Add item to carousel */
this.addItem = function (bitmap, attributes) {
  var item = new lib.CarouselItem();
  var id = this.items.push(item) - 1;

  item.gotoAndStop('enter');
  if (item.textContainer) {
	  // Add dynamic text, access item props using the attributes object
	  // Access all JSON data, using the payload object
	  item.textContainer.title.text = attributes.title || '';
	  item.textContainer.description.text = attributes.des || '';
  }
```

The important part is this line: `item.textContainer.title.text = attributes.title || '';`.
Breaking it down, this essentially says:
1. For the current `item`.
2. Go inside the `textContainer`.
3. Find the dynamic text object named `title` and set the text content to the value of the `title` node from the JSON.

We can access the product object from the JSON using the `attributes` variable. 
So to get the value of `des` from the product, we'll use `attributes.des`.

The `|| ''` part is just a failsafe in case `title` or `des` or any node cannot be found in the JSON.
Lastly, we should never forget the semicolon (`;`) after the line.

You can duplicate that line depending on how many dynamic text objects you want or you can also
remove them if not used. Just make sure that they are all inside the `if` statement.

### Adding custom fonts

Adobe Animate supports using Google Fonts in Dynamic Text objects, 
read more in [this article](https://helpx.adobe.com/animate/using/google-fonts.html).

:exclamation: Font files take a lot of space. Keep the number of dynamic
fonts to a minimum.

To begin, first get a TTF or OTF file of the font you wish to use. Head over
to [transfonter.org](https://transfonter.org/) to convert your fonts to WOFF.
Either upload your font or drag and drop it in the page. Make sure only the WOFF
type is checked in the formats selector. Once done, click Convert and download the files.

After downloading, extract the ZIP file and it will give you the WOFF version
of your font and a CSS file. You can safely ignore the CSS file.

Copy the WOFF file inside the **`fonts`** folder of your project. 
Then, open the **`fonts.css`** file, delete the contents, and paste in the following code.

```css
@font-face {
	font-family: '[name of your font]';
	src: url('[name of your WOFF file].woff') format('woff');
}
```

The name of your font is not how it appears inside Animate. You need to determine
how it is named inside the code generated by Adobe Animate. To do this you need
to first publish your project, open the JS file in and look for the name of your
Dynamic Text object. For example, if you want to know the name of the font used
by the **`title`** text object, you need to search for "`title`".

The code section you'll be looking for looks like this:

```js
// Title
this.title = new cjs.Text("[Your Placeholder Text]", "14px 'Circular Std Book'", "#1F1C1F");
this.title.name = "title";
this.title.textAlign = "center";
this.title.lineHeight = 18;
this.title.lineWidth = 226;
this.title.parent = this;
```

Notice the "`Circular Std Book`" part after the "`14px`" — that's the font name.
Your **`fonts.css`** code should now look like this:

```css
@font-face {
	font-family: 'Circular Std Book';
	src: url('[name of your WOFF file].woff') format('woff');
}
```

**The font needs to be installed whenever to publish your project**.
You can test if it works by opening your creative without the font installed.
**DO NOT USE** Animate's Play Movie feature to test the dynamic font
as it will publish your project and break the font name.