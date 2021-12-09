Dynamic carousel pulls the carousel from a JSON file either locally hosted or on a CDN.
The usual setup during development is bundling the dynamic data (JSON and carousel images)
with each creative unit before sending them to the client to upload to their CDN.

To start, download and open the **[Dynamic Carousel Template](https://github.com/gerardbalaoro/wideout-quantcast/raw/develop/templates/Carousel_Dynamic_Template.zip)**.

## Preparing the files

To get started, these are the important folders you need to copy to your project.

- **`data`** - contains all dynamically loaded data (JSON and carousel images)
- **`fonts`** - contains all dynamically loaded fonts to be used in the carousel if there are any

The data folder needs to be the same for all creative sizes of the same campaign and set.
You can remove the fonts folder for units that don't have a dynamic text (only images are shown)
but you would need to edit the actions code.

Inside the data folder, rename the file **`campaign.json`** to the campaign name
for this creative. Make sure to keep the **`.json`** at the end. This is really
not necessary but done to easily distinguish JSON files for specific campaigns.

Take all the product images you need to show in the carousel. Make sure that they
are the same dimensions are high quality enough to be used in larger creatives as
the data.

## Writing the JSON file

The next step is to prepare the JSON file. It has two parts, the configuration
and the products. The description for each node are:

- **`quantToChoose`** - must be a positive number. The JSON file can contain as many products
as you want, this limits the number of items that will be displayed in the carousel.
- **`staticDuration`** - must be a positive number. This determines how many milliseconds each
product will stay visible before moving on to the next.
- **`loops`** - must be a positive number or zero. This determines how many times the autoplay
animation of the carousel will repeat. A value of 0 will make the carousel play once. A value of 1 will make the carousel play twice.
- **`products`** - an array that contains each product that can be shown in the carousel.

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

```json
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

## Importing the template

