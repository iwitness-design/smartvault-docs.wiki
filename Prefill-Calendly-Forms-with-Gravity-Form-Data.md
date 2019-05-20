When you have a user fill out a Gravity Forms that directs them to filling out a Calendly form next, you can use the `[sv-calendly]` shortcode to load the Calendly form as well as have it auto populate based on the data sent over. This page will walk you through how to do this.

## Prerequisites
You will need the following to begin with for this to work properly:
1. A Gravity Form
2. A Calendly URL
3. The Gravity Form must be setup to pass the field data via query string (this is a setting in the Gravity Forms confirmations section)
4. A landing page where you want the Calendly calendar to show.

## Using the Shortcode
Once you have the above mentioned in place you will then navigate to the landing page. You can enable the Page Builder template and use Beaver Builder for this page if you haven't done so already. Add a Text Editor element to the page where you want the calendar to show.

The shortcode has one **required** option which is the URL. At this point you can add the shortcode like this:

`[sv-calendly url="calendly.com/some-calendar-id"]`

This will output the iframe for Calendly and you don't need to do anything further to make it work. The next part is making it so that it can auto populate the field data from Gravity Forms and insert it into the Calendly form. We have a completely customizable way to do this using some more shortcode attributes. 

We will use the following image for the next part of this description.

[[https://www.screencast.com/t/8t5ufS7a|alt=Mapping Fields]]

The first part is determining the field name we need from Calendly. We can do this by inspecting the field in the browser and looking at it's `name` attribute. This can be seen on the lower side of the image in the red square. Second, we need to know the name of the query parameter that Gravity Forms is passing to the page. We can see this in the upper part of the image in the blue box. The final piece is to tell the iframe what data we are using for which field. So using the image again, if we want to prefill the `First Name` field of the Calendly form then it would look something like this:

`[sv-calendly url="calendly.com/some-calendar-id" first_name="firstName"]`

Then you would just repeat this for any field you want to prefill on the Calendly form. The shortcode is dynamic and will look for the correct data based on the field map you provide it.

You will want to be careful with the URL parameters if they include spaces. You will notice this if it looks like `First%20Name` - the `%20` is the browser replacing the space. If this is the case for one of your parameters then you can just replace the `%20` with an underscore when you are mapping it like this: `first_name="First_Name"` and that should do the trick.

