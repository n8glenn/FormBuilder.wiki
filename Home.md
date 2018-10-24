# Form Builder for iOS
## Display and Input Data on Forms the Easy(er) Way
Form Builder for iOS is an open source swift library that allows you to format and display static data as well as data entry elements on views quickly and easily.  All you have to do is create a “spec” data file that describes the layout of your view and create a subclass of the main form builder class, called “FormViewController”, that uses your data file!  That’s it!  Once you have done this, you will be displaying a data entry form or static content form, and you will have the ability to interact with this form through the delegate methods of the form.  The form can be dynamically updated any way you want based on user input.  You can also set up custom data validation (in your data file of course) and you can customize the appearance of your fields.  You can enable alternating colors for the lines in your view, you can set the border width between fields and lines, the margins between elements within fields, the background colors of fields, the font size, face and color for fields, and even the orientation of the fields (vertical or horizontal, etc.). The visual styles can be set for the entire form, a section of the form, a line within a section, or a field within a line.  Styles override higher level styles, so that each element can be customized individually.  You can create just about any appearance you want in this way, but wait, there’s more!  You can even add custom views for types of fields, and again, these can be defined for the entire form, a section, a line, or an individual field!  In other words, you can have each field in your form look entirely different if you really want to punish yourself.  The form builder will allow you to view or edit data, and control which fields can be edited by the current user.  In view mode, the data is displayed in a clean manner that’s suitable for sharing or printing, but it is not interactive.  In edit mode, the elements of the form are interactive and can accept new data.  When the user is done editing, the form will validate the data and if there are any errors, it will call a delegate function which you can use to display errors however you like.  If there are no validation errors, the form will call a different delegate function that will allow you to cancel the changes or save them, depending on the user preference.  All you have to do is load data from the object you wish to display into the form at the beginning, then display validation errors (optionally, there is a default method for this which will be called if you don’t override it), then if the user decides to cancel, dismiss the view, or if the user decides to save, load the form data back into your object.  How simple is that?  Pretty simple, if you ask me.  Of course, what you want to know is how to do all this, so sit back, relax, and take a few precious minutes to peruse this document completely, and in return, I will give you step by step, detailed instructions on how to use Form Builder, how to customize the appearance of the views, how to handle the delegate methods, and even how to customize the views!  You’re welcome.


## Using Form Builder
### Install Form Builder

   Use cocoa pods

### Subclass FormViewController

### Add a new file to the project and select “FormViewController” as the parent class.

![Subclassing FormViewController](https://drive.google.com/open?id=1C_ff6ozyuGBDrffKai4_mtP7Ux64CIGB)
You may notice that I have created a simple test object called “Address” to display in my form.  I am loading some test data into my address object to display in the form later, and I’m also calling “loadDataFile” and passing in “Contact” because that is the name of my data file for this form, but I’m getting a little ahead of myself here, in the next step, we will make this data file.





### Create a Specification File for your Form

Each form should have it’s own specification (data) file, to describe the form as well as the elements displayed within it.  In truth there is a lot to do here because this file handles much of the complexity of the data display and input, but the good news is it’s logically laid out and I have provided documentation and examples to help you.  There is no default form spec file provided, so you will need to provide this file for every form.  Here is a partial example:

This file is a form specification or “spec” file.  The format of the file is explained in the comments at the top.  First, let’s take a look at what is represented in the file:

     // this is a sample form specification file which shows all of the different fields and attributes you can set.
     // you may want to use this as a guide to build your own form spec.  notice that the file format is thus:
     // [keyword] [value block] // comment
     // the value block is everything after the keyword and before the comment or newline character,
     // excluding the whitespace before the first character and after the last character.
     // you don't need to surround your value block in quotes, but you do need to pay close attention to tabs or spaces which specify indentation.
     // indentation determines whether objects represented in this file are siblings or have a parent child relationship.
     // for instance, if you want to specify properties for a section, you must use the "section" keyword, then new line
     // then make a line with indentation level greater than that of the section line for each property to be specified for that item.
     // if a line does not have a greater indentation level, it will be treated as a new object and not a property of your previous object.
     // for long text values, such as labels or text areas, you may want to split up the value over multiple lines.
     // to do this you simply put an underscore character ("_") at the end of the line, after a trailing space.
     // the next line will be a continuation of the value from the previous line, and you can do this as any times as you wish.
     // you can also put a comment after the trailing underscore if you want.
     // quotation marks do not have to be escaped in value blocks, and if you want to format text with newlines or tabs,
     // just use the "\t" or "\n" or "\r" character sequences.

     style #Form                         		// the default form style class, you can use a custom style class here if you want.
     section                             		// start the first section
	     id Address                      		// each element must have an id so we can refer back to it later
	     style #Section                  		// the default section style class
	     title Address Section           		// the title for this section, "Address Section".
	     collapsible true                		// this section is collapsible, default is false
	     collapsed false                 		// initially show the section as expanded
	     allows-add true                 		// allow the user to add new items
	     add-items                       		// here is the list of items the user can add
		     section                     	// add a new section identical to this one
		     image                       	// add an image picker to this section
		     label                       	// add a label to this section
		     signature                   	// add a signature field to this section
	     line                            		// here we start specifying the lines to display, each section is composed of lines of data
		     id AddressHeading 		        // the id of this line
		     style #Line                 	// the default line style class
		     field                       	// here we specify the fields for this line, each line is composed of one or more fields.
			     id AddressHeading          // the id for this field.
			     style #Field            	// the default field style class
			     type heading            	// this is a heading field.
			     caption Address         	// this field has a label of "Address"
	     line
		     id Street
		     field
			     id Street
            		     style #Field
			     type text
			     caption Street
			     required true

This is the first part of the sample form spec file, provided with this library, called “Contact.spec”.  You can see in this file examples of how to do everything that’s possible to do with form builder, and again, the format is explained in the comments at the top of the file.  Basically, it is designed to allow you to quickly and easily represent the following objects with as little typing as possible:

The Form
Sections in the form
Lines in each section
Fields in each line
Requirements for each field.
Option sets or links to option sets (in the Settings file) for certain field types like combo boxes.




### Implement the Delegate Functions

Now we’re ready to get down to business!  There are just four delegate functions we will need to override in our “FormViewController” subclass in order to load our data into the form, deal with updates to the data (we can change our form however we want based on user input… yeah… it’s that awesome) and deal with validation errors or optionally save the data back to our object.  But first things first, as I mentioned before we need to load our data file before we do anything else, so in the form load method, be sure to call “loadDataFile” with the name of the data file we created:


Now that we’ve done that, let’s populate our form!  When the “loadDataFile” method completes, it will call “populate” in our subclass, so let’s override “populate” and give it some data to display, like so:
We are now displaying data in our form, but how do we deal with user input and update our form based on what the user wants?  For instance, if we select a different country for our address, how do we make sure the right text fields are displayed?  The US has “zip code”, but Canada has “postal code” and “province” instead of “state”, so let’s override “fieldValueChanged”, which will be called when the user interacts with any input element, like this:




Of course there is a lot of code in the middle so let’s skip over that and show the end of the function…
Notice that we call “updateDisplay” at the end, this should never be called on updates to text input, and it should only be called when you have modified the form In some way, because otherwise it will be unnecessary and may negatively impact performance or data input.  Now we are interacting with the user and updating the form based on user input, but what happens when the user wants to save or cancel?  If they try to save, the form builder will first check to make sure the data is valid and if it isn’t, it’s going to let us know.  There is a default error popup that details validation errors, but if we don’t like how that looks, then we can optionally override “validationFailed” and handle validation errors in the way we think is best, like this:

So we get a list of exceptions, with the field and the error, and we can show a popover, or alert view, or whatever we want.  But what happens when disaster strikes and there are no errors?!  We will need to save the data as a last resort, so we will override “save”, like this:


Remember our old “address” object from before?  Well, we loaded our form with the data from this object, so now that we have updated the form, we will save it back.  One thing to note is that we access our fields in a very convenient way, by calling the “field” method of our form and passing in a path to the field as a string!  The path string works like this — “[section id].[line id].[field id]” — and if our line has only one field, we can omit the field part because really, we know which field it is if there’s only one, right?  And of course, the only thing left to do is handle the rare occurrence when the user suddenly realizes it’s all meaningless and cancels because really, what’s the point?  So we override “discard”, like this:

The main point here is we’re not saving anything back to our object, all of the data we input or modified will go away and whatever was originally in the form will be put back, so we don’t have to worry about accidentally updating our object when we don’t mean to do that.  You won’t usually need to override this thing but I guess you can if you want to for some weird reason.

Using Settings

Our address has certain types of data which are chosen from a set of predefined values, which translated to English means that we have things like states and countries that users will choose using a combo box or an option set.  It would be a pain in the butt to define these in every form, so I’ve defined them for you in a file called “Settings.spec”, this file contains a collection of Option sets, each given a name, that can be referenced in our form spec file.  So in other words, you don’t have to list out every state to use in your combo box, you just reference the “States” option set and it will be loaded into your combo box based on what’s in the settings file.  You can also make your own settings spec file and include it in your project, and load it at app load time, like this:

        FBSettings.shared.load(file: "MySettings")

This loads a settings file called “MySettings.spec”, and in this file you can either define your own option sets or add items to existing option sets.  Of course, for small sets or one time use, you can include an option set in line in your form spec file as you define a combo box or option set field as well.  Each option set is composed of items, which each have a string id and a string label.  The label is what appears in the user interface, and the id is what gets inserted into the form data when an item is selected.  The default option sets are Country, State, Delivery, WeekDay, Month and TimeZone.  The settings file also contains formats for displaying dates, times, emails, zip codes etc.  You can also add your own formats as well, and these formats will be used if we add them as a requirement to a field to validate input or display data.

Now that we have set up our form, loaded data into it, updated the data, and finally made use of that data, let’s talk about making our form look nice.

Styling the Form

Styling is done through style sheets, specifically there is a default style sheet called “Style.css”, and we can add our own style sheet to our project and load it when the app starts like this:

        FBStyleSet.shared.load(file: “MyStyle")


This code is loading a style sheet called “MyStyle.css” which modifies the default styles.  This file can override any part of the default style or change the style to something completely different.  You can control the background of each input field, the border width between fields, border color, margin width inside fields, and the text size, font family, and color for field captions and input areas.  You can also choose how you want the elements within fields to be arranged, vertically, horizontally, etc.  You can even override the views to use for each input type, so that you can build your own input fields to use instead of the defaults (more on that later).  You can set each style preference for the entire app, for a form, for a section, for a row, or for an individual field.

That’s basically it, we have covered all of the necessary bases, but we may want to do all sorts of crazy things with our form that aren’t covered by the visual styles or orientation types that are provided by default, so let’s talk about…

### Creating Custom Views for Fields

So let’s say we want to create a customized text input field, first we will add a file to our project, and select “TextFieldView” as the parent class.  Next we will add a view to our project and name it the same thing as our new subclass, and go to interface builder and set the class of our view to our new subclass as well.  Next we will specify in our Style.css file that we are using this new subclass to represent text fields, (again, this can be done for the entire app, for a form, for a section, for a line, or for a single field, depending on which style class we modify) and we are done!  Well, not quite, because our new custom view is just blank and does nothing, but we can add controls via the interface builder, or programmatically, and override a few simple methods to make everything work just the way we want and display in some crazy way that nobody ever thought of before. 

    override func height() -> CGFloat
    {
        // height is where we decide how high this field should be
        return 50.0
    }
    
    override func updateDisplay(label:String, text:String, required:Bool)
    {
        // updateDisplay is where we add subviews to our field view programmatically and set up the behaviors for buttons, etc.
    }
    
    override func layoutSubviews()
    {
        // layoutSubviews is where we position all of the subviews of the form in relation to each other.
    }

The above is a list of the methods you will want to override in your subclass, the height function controls the height of your field in the form, updateDisplay sets up the subviews and wires up subviews to event handlers, and layoutSubviews is where you position subviews in relation to each other.  In the example project is a simple example of how to create a custom combo box view, called “MyCombo”.  It doesn’t do much but it will show you how to get started.  For each field type, you can create a custom view the same way, and it would be a good idea to look at the “updateDisplay”, “layoutSubviews”, and “height” for the default views to get an idea of how you should proceed with your custom view.  You should try to replicate the functionality of the default views and modify them so that your custom view works as necessary to provide your desired results.







