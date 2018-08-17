Hybrid Mobile Application that receives data from API calls to GCcollab. Cordova/PhoneGap mobile application created with Framework7(F7). Application APK and IPA files are built using PhoneGap Build.

## / - Root
First layer is the PhoneGap files and directories. 
* **config.xml** is for PhoneGap Build configurations, used when it builds the APK and IPA files.
* **res** directory is for app store resources holds the applications icons, and screens. 
* **www** is for the web application.

## /www
Contains all the files related to the actual application. 

### Index.html
**www/index.html** is the start file. It adds Stylesheets, favicons, and scripts. It also contains the F7 app element, main-view element, as well as the HTML for Splash Page, Left Panel main menu, and default F7 components: popup and likes-popup.

### App.js
**www/js/app.js** is where the Framework7 app and options are created ('#app') and Dom7 is defined ($$). The data variable when creating the Framework7 instance is used to hold references for different content. Each List Page has an object with the page's Limit integer, reference to its action, object of references for the filters, and object of references for each tab. Each tab has its ID string, 'Each' function, 'Request’ function, reference to the type of content and reference for header content. Each type of content also has an object with variables for comments, and ID. Routes is another variable passed into the #app options, which is defined in routes.js.

app.js also contains some functions potentially needed by all pages: external links handling, logout button, Image Viewer, and Social Sharing.

### Routes.js
**www/js/routes.js** holds the array of route objects. In F7, the path needed to link or redirect to an app page is defined in routes as the path variable. File location is 'url' variable, or 'componentUrl'. Some pages are setup with async functions to pass in more information to the template/component page. See Framework7 documentation on routing for full details.

Example:

path: /list-template/:page/ 

:page is a way to pass a string into the route. It is used for a reference for the page name, which can be found in the app.js data, and used to get the other information for the page. 

async: uses page reference to grab the app data. It creates a navbar with the page name, an array for tabs and tabObjects (GCT.js) for each tab.

The resolve specifies the HTML page location and context is the variables being passed into the page. The context information is used by the template/component. 

### GCcollab.js
**www/js/gccollab.js** is mostly for page-specific logic for pages that are not in component/template pages (Sign-in, post-wire, and post-opp), as well as some component event code for panel and dialog open/close events. It Holds a few functions: AppOpen for setting index page, checking language/logged in and setting user profile, ShowProfile to route to user profile, and ShowProfileSheet to open sheet modal with user information. 

### GCT.js
**www/js/GCT.js** is for the majority of functions the application uses, mostly grouped together by similar usage. 
* **GCTtxt** functions are functions that take an object, reference, or variables, and create the HTML for different parts and returns it. Examples: GCTtxt.Blog creates the html for a blog located on an entity page. GCTtxt.txtBlog creates the html for a blog located on a list page.
* **GCTEach** is for handling the variables for different entities returned from the API. It receives the data.result, saves the result variables in the format needed, and returns the result from passing those variables to the related GCTtxt function. App data with tab each functions are references to functions located here. 
* **GCTEach** also contains ContentSuccess function. ContentSuccess uses the data and the tab object. When the API is successful, the results get sent to the ContentSuccess, which handles the content and passes it to the correct GCTEach function. This content is taken from the given tabObject which is created from the app data. It also handles the tab's variables, the page's elements to be focused and the EndOfContent message. 
* **GCTtabs** is for functions regarding tab objects. It is currently under used, only having the TabReset function. TabReset uses the tab object to reset the offset, and loaded variables, as well as empty the list element and more button. TabReset will call the tabObjects request function so that the page can be populated again. 
* **GCTLang** is for the functions regarding language: setting language and translating. 
* **GCTUser** is for the functions and requests regarding User information, such as logging in, setting cookies, and user actions like colleague approval and leaving groups. 
* **GCTrequests** is for functions with requests to the API and a few redirects to pages that will have requests. App data with tab request functions are references to functions located here. 
* **GCT** is for generally important functions: FireLink is for handling urls/pages, SiteLinks is to open content within the site rather than the app. SetLinks handles links in content to be triggered properly, such as with FireLink. ViewPost redirects to the correct entity page. MoreOptions creates the proper popover with options for the entity. 
* Also has loose functions. Such as the ones regarding notifications/feedback via Toast, or In Page Text, while also providing information to a screen-reader.

### Lang.js
**www/js/Lang.js** holds the French and English translations for phrases/words.

### collab.css
**www/css/collab.css** is for custom CSS. 

### pages
**www/pages** directory holds the HTML pages and components/templates for the application. 

### static
**www/pages/static** is the HTML elements for the static plain pages, such as About and Privacy Notice. 

### entity-template.html
**www/pages/entity-template.html** is a component template page for entities (blogs, discussions, wires, etc.). 

### list-template.html
**www/pages/list-template.html** is a component template page for lists of entities (Home, Wires, Blogs, etc.).

### plain-template.html
**www/pages/plain-template.html** is a component template page for static pages (About English, Privacy Notice French, etc.).

### post-entity.html
**www/pages/post-entity.html** is a component template page for some New Post pages (Blog, Discussion, Event).

### profile-template.html
**www/pages/profile-template.html** is a component template page for User and Group profile pages. 

## Types of Pages
* **Entity**: www/pages/entity-template.html & doc.html

* **List**: www/pages/list-template.html

* **Profiles**: www/pages/profile-template.html

* **Static**: www/pages/plain-template.html &  www/pages/static/*.html

* **New Post**: www/pages/post-entity.html & post-opportunity.html & post-wire.html & wire.reply.html

## Accessibility: Screen Reader (SR) Users 

### List Pages
For List pages the decisions made for accessibility were based on having a SR user being able to get the summary of the content without having to go through a lot of elements. To make list pages accessible, the cards visual aspects are aria-hidden and the SR instead has a label as the first element. This will provide the text summary, such as in the wire list a wire post could show “Brandon Gould at 2:30 Hello GCcollab!” and then the following element for the SR would be the MoreOptions menu button which provides the basics links/options such as View Post, View User Profile and Report allowing the SR user to route to the page with the content they are interested in, which would provide full interaction, rather than the streamlined list version. 

### Notifications / Feedback
Notifications/Feedback: A combination of Dialogues, Toasts, text, and SR-text are used based on the situation
* **NotificationToastSR** : Toast + SR text + extra used for specifics (ie disable buttons) Focus set to SR text. Default toast, for successful feedback.
* **NotificationTempToastSR** : Toast + SR text: SR text removed on toast close. Focus set to SR text, and back to original obj on toast close. Failed API, so give that feedback as toast and sr-text, but the original button can be tried again to get it to work. 
* **NotificationCardText** : Text formated and replaces container. Focus set to text. For in list notifcations, such as deleting an entity. Or in friends list approving/decline one, remove buttons but leave user information with success message. 