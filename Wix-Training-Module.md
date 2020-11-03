# Overview

**Technology Used:** Wix

**Training Level:** Beginner

The focus of this training module is for students to develop a responsive HTML5 website using
the Wix cloud-based development service. Students will be able to follow along with the
instructor as he/she demonstrates how to use the Wix editor. Once the demonstration is
concluded students will then demonstrate how to add HTML elements to a page, create a form
that is tied to persistence, and use an external API.

# Learning Objectives

* The student will demonstrate adding and editing HTML elements using the Wix editor.
* The student will demonstrate how to create a form and link it to a dataset using Wix’s
* built in database.
* The student will demonstrate how to make a call to an external API through backend/frontend code.

# Demonstration
[Click here for a Video of the demonstration](https://www.screencast.com/t/y0ssoI9Kld4)

[Click here for the Google docs version](https://docs.google.com/viewerng/viewer?url=https://trello-attachments.s3.amazonaws.com/5f7ec3487b5284394d7a98f4/5f9855dc7c7e1652dfab25f6/d4118174786a73474de83828b7df243b/Wix_Demonstration.docx)

[Click here to view a PowerPoint presentation on Wix](https://docs.google.com/viewerng/viewer?url=https://trello-attachments.s3.amazonaws.com/5f7ec3487b5284394d7a98f4/5f9854d28d75596e2fd22e54/4b562cf3a20e89a1b5c148504ba488b1/Wix.pptx)

## What is Wix?

Wix is a content management system that allows users to create HTML5 websites through the
use of drag and drop features.

## Getting Started

To begin using Wix, simply go to [Wix.com](https://www.wix.com/) and create a free Wix account.

## Creating a New Site From Your Dashboard

1. Click on “My Sites” on the navigation bar.
1. Click “Create New Site.”
3. Choose the type of website you wish to make.
4. Select “create your website with the editor” option.
5. Choose a template or choose to create a blank website (click on blank templates
in the upper right).

Wix will generate your site and load you into the editor.

## Navigating the Editor

Tools to edit your site can be found on the left-hand side of the editor. The tools include the
following:
* Menus and Pages
* Background (edit/ change background)
* Add (allows you to add HTML elements to your page)
* Add Apps (adds applications to your site)
* Media (find or upload media)
* Start Blogging (start a blog)
* Bookings (allows users to book and pay for your services)
* Content Manager (access persistence for you site)

## Dev Mode

Developer Mode (Dev Mode) gives you additional functionality for editing your site. Once Dev
Mode is activated, you will be able to add/edit backend and frontend code and add packages
(NPM).

To enable Dev Mode simply click on Dev Mode located on the navigation bar.

## Use Wix Content Manager to add persistence to your site

### Create a Collection

1. Click on the Content Manger tool (last option in the tools menu).
2. Click “Create New Collection.”
3. Enter a name for your collection.
4. Under “What’s this collection for?” choose” Custom Use.”
5. Click “Set Custom Permissions” button.
6. Set the following:
6.1. Who can read content from this collection? Admin
6.2. Who can create content for this collection? Anyone
6.3. Who can update content from this collection? Admin
6.4. Who can delete content from this collection? Admin
7. Once created, your collection will open in the Content Manager sandbox.
8. Click on the “+” in the header or selected “+ New Item” button.
9. Add columns for Name, Email, and PhoneNumber.
10. Close the Content Manager.

### Connect to Your Collection

1. Add a new page to your site titled “Forms” by navigating to the “Site Menu” tool (first option) and
selecting the “+ Add Page” button.
2. On the forms page add a user input box.
3. Click on the setting for the box you just created and edit the placeholder text to read “Add your
Name.”
4. Ensure that the “required” box is checked.
5. Close the setting and then click on the “Connect to Data” button.
6. Select your dataset under “Connect a dataset.”
7. Chose the “Name” value under “Value connects to.”
8. Add two more input boxes for Email and Phone Number and connect them to the appropriate value
(you can uncheck the required option for Phone Number if you wish).
9. Add a button and change the text to submit.
10. Select your dataset.
11. Set the click action to “Submit.”
12. (optional) Add success/ failure messages.
13. Choose an option for what happens when successful.
14. Test your persistence by:
15. Clicking Preview site.
16. Add data to the input boxes and click submit.
17. Return to the editor and open the Content Manager (you should see the data that you
just entered).

### Use an External API

**Get Your API key**

For this demonstration we will be using the [OpenWeatherMap](https://openweathermap.org/) API. Subscribe to Current Weather
Data.

### Create Backend Code

1. Ensure Dev Mode is turned on.
2. On the left-hand side click on the curly braces to open up your code files.
3. Hover over “Backend” and click on the plus sign to add a new code file.
4. Select JSW New Web Module and name it “Weather.”
5. Delete the starter code in Weather.jsw.
6. Import the API using wix-fetch.
7. Create an export function that excepts city as a parameter and has two variables const url
and const key [(click here to view code)](https://github.com/dwing10/Wix_Training_Module/blob/master/WixTraingingModule/Weather.js).
8. Create a new page called “Weather Services.”
9. Add an input box, text box, and button to the Weather Services page.
10. Select the input text box and change the id to userInput (you can change the id in the
upper right-hand corner of the code editor).
11. Change the text box id to results (you can leave the button id as is).
12. Add an import statement that calls the getCurrentTemp function from the Weather.jsw to
the Weather Services frontend code.
13. Select the button and add a button click method (you can do this quickly by finding the
OnClick() method under event handlers on the right hand side of the code editor).
14. Add a method that fills the results text box with temperature information from the
OpenWeather API [(click here to view code)](https://github.com/dwing10/Wix_Training_Module/blob/master/WixTraingingModule/FrontEndCode.js).
15. Test the page by clicking on preview.
16. Enter a city name and view the results.