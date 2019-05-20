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

