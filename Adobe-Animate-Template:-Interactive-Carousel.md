To start, download and open the
<a href="../../raw/develop/templates/Carousel_Interactive_Template.zip" download>Interactive Carousel Template</a>.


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

## Importing the template

There are 3 layers from the template that you need to copy to your main timeline: **Carousel_Area**, **Carousel_Navigation**, and **Carousel_Actions**.

The **Carousel_Actions** layer contains two keyframes with the following labels.

- **`carousel_load`** — This must be placed in the first frame as it is reponsible
for setting up the carousel in general.
- **`carousel_play`** - This can be placed in any frame after **`carousel_load`**.
This begins the carousel autoplay.

The **Carousel_Dots** layer contains the dots with the user can hover over
to manually switch the carousel items. You may safely hide this layer if not needed.

The **Carousel_Items** layer contains the actual carousel.

:exclamation: When making edits, make sure to not change the labels and instance
names of the symbols.

### Configuration

Select the **`carousel_load`** frame in the **Carousel_Actions** layer
and open the Actions panel through the context menu or by pressing <kbd>F9</kbd>.

The important part is the **`settings`** variable. Here, you'll be able to
change some of the carousel features.

- **`repeats`** — Must be a positive number or zero. This determines how many times the autoplay
animation of the carousel will repeat. A value of 0 will make the carousel play once. A value of 1 will make the carousel play twice.
- **`activeItemDuratuon`** — Must be a positive number. This determines how many milliseconds each
product will stay visible before moving on to the next.
- **`animateOnStart`** — Must be a `true` or `false`. This determines whether the first item should
animate on autoplay or if you'd like it to be already visible on load.

Most of the code is annotated to help you understand how they work.

<br/>

## Editing the navigation dots

To add, delete, or move dots, simply go inside the **Carousel_Dots** symbol.
Here, you'll see three (3) dots for the three (3) default items. You can arrange
and transfrom each of them however you like.

The layer names are for development purposes only. Naming the layer "**Dot_1**" does not
automatically bind it to the first item. The dots are ordered based on how they appear
in the timeline: the bottom most layer will be for the first item and the top most
will be for the last item.

By default, each dot layer uses the same **Carousel_Dot** symbol.  
Inside this symbol you will only see 2 frames, one named "normal" then
the other named "active". It is important to not update these labels. You can change the color
and shape of the dots. The first ("normal") frame is the default style. The second ("active") 
frame is what it looks like when the item is selected or when you hover over the dot. 
**Note that editing one dot will update them all**.

If you wish to use an entirely different navigation for each item. You're free to create
your own symbol. Just remember that this symbol must also have two frames with the first frame
labeled "normal" and the second labeled "active". To attach this symbol to a specific item,
just replace the objects in that layer.

<br/>

## Editing the carousel

Editing the carousel items follows the same work flow as editing the navigation dots.
Go inside the **Carousel_Items** symbol and you'll see layers with correspond to
each carousel item. The order is also determined by their order in the timeline: 
the bottom most layer is the first item and the top most is the last.

Each item is a separate symbol but has the following structure.
- It has an Actions layer that contain four labeled keyframes:
	- **`enter_start`** marks the beginning of the enter animation
	- **`enter_end`** marks the end of the enter animation when the item is "active"
	- **`leave_start`** marks the start of the exit animation starting when item is "active"
	- **`leave_end`** marks the end of the exit animation
- The first few frames (1-10) should be left in the "active" state of the item
so that Animate will show that state when editing from the main timeline.

To safely add a new item, you can duplicate an existing symbol and add it
in the new layer.