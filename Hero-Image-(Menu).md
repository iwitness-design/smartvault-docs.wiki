# Hero Images in the Main Navigation

This document will explain how to add and remove the hero image from the main navigation.

## Adding An Image

###  Backend
The first step is to log in to the WordPress backend and head to the widgets area.

 ![WordPress Widgets Menu](https://user-images.githubusercontent.com/2645164/60298818-91f38100-98e8-11e9-9917-0d38c04fce09.png)

Once you are on the widget page you will see the 4 primary widget areas that make up the main navigation menu.

![Main Nav Widgets](https://user-images.githubusercontent.com/2645164/60298819-91f38100-98e8-11e9-8abb-4d674cafc8ee.png)

Each section refers to a specific section of the main navigation. You can tell which is which by reading the text after the `-`. For example, `Main Navigation - Features` will adjust the `Features` dropdown area on the main navigation. The next step will be to find out which section you want to add the image to. In this example, we will use the `Features` section. Now you will want to grab the `Images` widget and drag it over to the top of the section. Once you move the widget over it should automatically open up and then you will click on `Add Image`.

![Move Image Widget](https://user-images.githubusercontent.com/2645164/60298820-928c1780-98e8-11e9-9e30-2dd6a3ba33a4.png)

![Add Image](https://user-images.githubusercontent.com/2645164/60298822-928c1780-98e8-11e9-8790-48fe754c1459.png)

After clicking on `Add Image` you should see a familiar interface. This next part has a few labeled steps, so the numbers in the picture will correspond to the following list of items.

1. You can upload images or select an image that already exists in the media library. 
2. After selecting your image you will need to find the additional options in the side panel. If you need to add a custom URL to the link this is the text box you would add that link to.
3. Generally speaking, you will want to add the full-size image if it is already designed in the correct dimensions. If it is not, then you can play with this setting a bit.
4. Finalize by clicking the `Add to Widget` button.
5. (second image) After you have added the image to the widget you will just need to save the changes.

![Add image to widget](https://user-images.githubusercontent.com/2645164/60298823-928c1780-98e8-11e9-9bb5-6b4f36220a2b.png)

![save image widget](https://user-images.githubusercontent.com/2645164/60298817-91f38100-98e8-11e9-9a2b-64942e4ee54c.png)

That is all that is needed to get the image added to the navigation from the backend.

### Frontend

Now that you have added the image the final task is to get the CSS loading properly so the main navigation is still aligned properly. Luckily, all the code is in place already and can be easily toggled on or off by using a CSS comment. This section of the documentation will outline the steps needed to make this happen.

First, go to the frontend of the site and click on the `Customize` admin menu item (must be logged in to view this). After the panel opens head to the `Additional CSS` section by clicking on the item.

![customize menu](https://user-images.githubusercontent.com/2645164/60298827-9324ae00-98e8-11e9-8e9c-879e20a72eb0.png)

![additional css](https://user-images.githubusercontent.com/2645164/60298825-928c1780-98e8-11e9-83aa-86b5546301f5.png)

Inside of this panel, you will now see some code. Don't panic! The CSS we need is (at the time of this writing) on lines 32-67. Depending on the current setup this may look a bit different, but the code is all the same. In order to understand the next step, we need to talk a bit about what a comment is in CSS. 

![css](https://user-images.githubusercontent.com/2645164/60298826-928c1780-98e8-11e9-8755-105ed3266cd2.png)

We can use a few special characters in CSS to essentially "hide" some code. It tells the web browser not to execute it. We do this by wrapping whatever code we don't want to show in these: `/* */` Everything in between these will not render to the browser! Please also see some important notes later on regarding these.

It really is that simple. So to follow along with our example the complete code, uncommented, would look like this:

```
@media (max-width: 1023px) {
	.main-nav .widget_media_image {
		display: none !important;
	}
}
.main-nav .widget_media_image {
	width: 0;
	position: relative;
}

.main-nav .widget_media_image img {
	position: absolute;
	height: 100% !important;
	width: auto;
}

.main-nav--features .widget_media_image {
	padding-right: 283px;
}
.main-nav--features > .sub-menu {
		left: -31rem;
}

.main-nav--solutions .widget_media_image {
	padding-right: 253px;
}
.main-nav--solutions > .sub-menu {
	left: -28rem;
}

.main-nav--resources .widget_media_image {
	padding-right: 214px;
}
.main-nav--resources > .sub-menu {
	right: -11rem;
}
``` 

You probably will notice some of these have a suffix like `--solutions`. These tell us which portion of the navigation those styles are affecting. So if we want to enable only the `Features` styles since we are only adding an image there then we would need to make sure that section is uncommented and put comments around everything else. It would look like this:

```
@media (max-width: 1023px) {
	.main-nav .widget_media_image {
		display: none !important;
	}
}
.main-nav .widget_media_image {
	width: 0;
	position: relative;
}

.main-nav .widget_media_image img {
	position: absolute;
	height: 100% !important;
	width: auto;
}

.main-nav--features .widget_media_image {
	padding-right: 283px;
}
.main-nav--features > .sub-menu {
		left: -31rem;
}
/*
.main-nav--solutions .widget_media_image {
	padding-right: 253px;
}
.main-nav--solutions > .sub-menu {
	left: -28rem;
}

.main-nav--resources .widget_media_image {
	padding-right: 214px;
}
.main-nav--resources > .sub-menu {
	right: -11rem;
}
*/
```

You will see we add a `/*` before the `.main-nav--solutions` section which tells us we are opening the comment. After the end of it all we add the matching `*/` which will close the comment. Everything in between those will not be rendered.

You might be curious about the code at the very top if:
```
@media (max-width: 1023px) {
	.main-nav .widget_media_image {
		display: none !important;
	}
}
.main-nav .widget_media_image {
	width: 0;
	position: relative;
}

.main-nav .widget_media_image img {
	position: absolute;
	height: 100% !important;
	width: auto;
}
```
These are some general styles that need to be enabled if any of the sections have a hero image, so we will need them if we add a hero image to any section. After you make the CSS changes you can test it out before saving to make sure that it worked correctly. After it looks ok then you can just click the publish button.

## Removing an image

In order to remove an image you just need to delete the widget out of the widget area and then comment out all of the CSS in the customizer (please see important notes about that below).

## Other

**Important Notes** about the comments in CSS. You cannot use the opening `/*` or closing `*/` within another comment. So you will need to make sure to remove any extras and only do it around the sections you need. One tricky example would be if you want to add an image to `Features` and `Resources` but not on `Solutions`. It would look like this:

```
@media (max-width: 1023px) {
	.main-nav .widget_media_image {
		display: none !important;
	}
}
.main-nav .widget_media_image {
	width: 0;
	position: relative;
}

.main-nav .widget_media_image img {
	position: absolute;
	height: 100% !important;
	width: auto;
}

.main-nav--features .widget_media_image {
	padding-right: 283px;
}
.main-nav--features > .sub-menu {
		left: -31rem;
}
/*
.main-nav--solutions .widget_media_image {
	padding-right: 253px;
}
.main-nav--solutions > .sub-menu {
	left: -28rem;
}
*/
.main-nav--resources .widget_media_image {
	padding-right: 214px;
}
.main-nav--resources > .sub-menu {
	right: -11rem;
}
```

This is all fine except that if you want to now remove the images you would go back in to comment the code out and you would run into issues if you just added an opening `/*` before line 32 and a closing `*/` after line 67. This would cause problems because now you have the other opening and closing `/* */` nested inside and this will break things. So just be sure to remove any `/* */` before wrapping large sections.