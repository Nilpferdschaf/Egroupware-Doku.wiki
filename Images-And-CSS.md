[<< The Nextmatch Widget](The-Nextmatch-Widget)[Javascript >>](Javascript)

## Images and CSS

Images and CSS are essential tools for building good looking user interfaces. A little icon here or there can make your app look much more vibrant and make navigating faster and easier. With CSS you have full control over everything from textsize to color or even animations. Egroupware makes using these technologies easy for you as a programmer. In this tutorial you will see how.

### Images

The default folder where images are stored in an app is `templates/default/images`. If you want special images for non-default skins, like pixelegg, those images go into `templates/$skin/images`.

#### Setting a Navbar Image

One of the first things you might want to do is get rid of the default navbar icon. The only thing you need to do to achieve this is designing a nice navbar icon and saving it as `navbar.png` to the `images/` folder. The image should be exactly 32x32 pixels in size. If you do not want to design your own, just use [this one](img/navbar.png).

It can take a while until EGroupware clears the cache where all the images are stored, so you do not have to worry if it does not show up immediatly. Usually it helps to restart the server.

###### command:
```shell
apachectl restart
```

Once it updates, the sidebox and navbar with your app will look like this:

![The sidebox with navbar image](img/40-sidebox.png) ![The navbar with navbar image](img/40.5-navbar.png)

#### Creating Image Buttons

You have already seen one part of this feature back in the section about [databases](../database_tools#delete_image). When you created the **Delete** submit button and set its _**Name**_ option to *"delete"*, a little trashcan appeared inside the button. These are standard keywords that are automatically detected by EGroupware. Here are all of them:

![All the previously styled buttons.](img/41-custom_buttons.png)

To make one, just use the corresponding keyword as the _**Name**_ option in the widget editor. As you can see from the screenshot, some of them even have their own special styling, like the **Delete** button.

#### Image-only Buttons

You can also create buttons that only contain images. One way to do this is to use the preexisting ones and just leaving the _**Label**_ option empty, but this way you can not use your own images. The images for image-only buttons should be 18x18 pixels. You can download a small collection of samples [here](img/icons.zip). The image files should all go into `$egw_installation/helloworld/templates/images`. To actually use them, create a new submit button in the eTemplate editor and put the filename of the image, **without the extension!**, into the _**Options**_ text field.

![The image shows how to fill out the widget editor.](img/42-creating_schedule_button.png)

If you do this and hit apply, the button should appear in the template. If it does not, then there might be caching problems again. Just wait a bit or restart the server. Below is a screenshot of buttons that make use of the sample button images. You can click on them and they work just like regular buttons.

![The sample icons converted to buttons.](img/43-custom_buttons.png)

#### Big Images

Finally, you might want to include big images into the ui of your app. For that, eTemplate comes with an image widget that does nothing but display an image. Open the widget editor, set the _**Type**_ to _**Image**_ and set the _**Name**_ to the image filename, **without the file extension!**

![The image shows how to configure the Image widget.](img/44-image_settings.png)

### CSS

#### Setting classes

eTemplate has some great features to layout the differrent ui elements of your app. You can control how everything is ordered using the Grid, HBox, VBox and other widgets. But if that is not enough or if you want some fine tuning, CSS is a quick and easy way to make your app look just the way you want it to.

First of all, all styling information goes into a single file, `helloworld/templates/default/app.css`. Now you just need to set the classes and ids of the ui elements to actually use it. In the widget editor, there is an option _**Span, Class**_. Here you can enter a span and classes for each widget, separated by a *","*. Try it out by opening the template *"helloworld.db_controls"*. Open the widget editor for the two text fields *"select[fname]"* and *"select[sname]"* and enter *",entry-select"* to give it the class *"entry-select"*.

![The select[fname] field now has CSS class entry-select](img/45-fname_with_classes.png) ![The select[sname] field now has CSS class entry-select](img/46-sname_with_classes.png)

Now open `helloworld/templates/default/app.css` and insert a little bit of CSS code.

###### app.css
```css
.entry-select {
    background: pink;
}
```

Now open the database control page of your app and see if it worked. The two entry select boxes should have a pink background.

![The entry select field with pink background](img/47-pink_boxes.png)

#### Using IDs

In addition to classes, eTemplate also assigns a unique identifier to each ui element whose _**Name**_ option has been set. Specifically, a ui element with the _**Name**_ *"$widgetname"* will be assigned the id *"$appname-$templatename_$widgetname"*.

The **delete it** button, whose _**Name**_ is *"delete"* still looks a bit out of place. That is because EGroupware automatically adds a certain margin before every delete button to separate it from other ui elements. This is usually very convenient, but looks bad in this specific case. You can remove the margin by adding the following CSS to `app.css`.

###### app.css
```css
#helloworld-db_controls_delete {
    margin-left: 0;
}
```

Save the file and refresh EGroupware. The button will now be right next to the text.

![The delete button is now right next to the text.](img/48-button_margin.png)

#### Using Firefox' Developer Tools to Make Styling Easier

The Firefox web browser provides some very helpful tools that let you edit the page's CSS without having to constantly refresh. The way EGroupware sets up each page makes using them a little bit tricky though. If you want to try them anyway, just follow these steps.

First of all, if you have not done so already, you should install [Firefox](https://www.mozilla.org/de/firefox/new/?utm_medium=referral&utm_source=firefox-com). When you are done, open up your EGroupware installation in Firefox, then right click somewhere onto the page and select _**Inspect Element**_ from the context menu.

![The inspect element option](img/49-inspect_element.png)

At the bottom of your screen, an area with lots of tabs and buttons should pop up. These are the developer tools. The way Egroupware works is that it renders each app in its own individual iframe. At the moment the development tools only target the root frame of the EGroupware website. Before you can use the developer tools, you will have to target the iframe containing your app. To do this, click on the button *"Select an iframe as the currently targeted document."*, as shown in the screenshot below. The iframe you want to choose is the one that ends in *"menuaction=helloworld.xyz.zyx"*.

![How to choose the right iFrame.](img/50-select_iframe.png)

Now open the style editor by clicking on the corresponding tab. If you want to know what all the other Tabs and buttons do, take a look at [Mozilla's official documentation](https://developer.mozilla.org/en-US/docs/Tools/Page_Inspector).

![Opening the style editor.](img/51-style_editor.png)

Firefox will now present you with a list of CSS files which are all included in the page somewhere. The one that belongs to your app is `app.css`. Select it in the left pane of the style editor.

![Select the correct file.](img/52-app_css.png)

`app.css` currently only has two rules: the ones you added earlier. It would be cool if the data rows within the Nextmatch widget had different colors to make them stand out a little bit. Type the following code into the style editor and watch every second row get slightly darker.

###### app.css
```css
.egwGridView_grid tr:nth-of-type(even) {
    background: lightgrey;
}
```

`.egwGridView_grid` is a CSS class that is set by EGroupware and is used for the HTML <table> that contains all the data of a Nextmatch widget.

![The Nextmatch widget with differently colored rows.](img/53-nm_rows.png)

Now you can go crazy and try adding all kinds of rules. The following one will indent the "change" ui elements a little bit to make them stand out.

###### app.css
```css
#helloworld-db_controls_change\[fname\], 
#helloworld-db_controls_change\[sname\], 
#helloworld-db_controls_change\[position\], 
#helloworld-db_controls_change\[dep_id\]{
    margin-left: 20px;
}
```

![The change ui is now indented.](img/54-prettyfied.png)

Once you are happy with your design, **DO NOT FORGET!** to copy and paste everything you edited into the `app.css` file. When you are editing in the Style Editor, you are only editing a local copy of the CSS file. Your changes need to be made permanent manually or all your work will be lost.

### Conclusion

This is all you need to know to get started with CSS and images in Egroupware. You now have access to everything they have to offer and full creative freedom over the look and feel of the user interface. The last big technology you might want to use is Javascript. This will be covered in the next section.

### Download

You can download the result of this section [here](../../downloads/06-images_and_css.zip).

[<< The Nextmatch Widget](The-Nextmatch-Widget)[Javascript >>](Javascript)

[^ Back to top](#top)