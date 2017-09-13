## What is Lazarus?

Lazarus Form Recovery is a free browser add-on for Firefox, Chrome and Safari that autosaves everything you type into any given web-form. We've all had the frustrating experience of spending ages getting a form entry just right, only to suffer rage and disgust when all that hard work is destroyed, whether it's a website timeout, a browser crash, a network failure, or just a cat wandering across the keyboard. Lazarus makes recovering from such mishaps painless in most cases, and we're working on the rest of them!  

## How do I use Lazarus?

It's really easy! Check out the 3 step guide.  


## Can I disable Lazarus for certain sites?

Yes, just open the Lazarus menu and select "Disable Lazarus on this site"


## The Lazarus icon is distracting, does it really have to be there?

The short answer is no, and we are working on another way to trigger the form recovery menu. The long answer is:

With Lazarus 3.0 we switched from using the browser context menu to injecting a Lazarus icon for several reasons...

* Some WYSIWYG online editors capture the right-click / control-click / double tap to show their own menu, and we can't easily inject a lazarus menu item into all of them.  

* Some Lazarus 2.x users were telling us they tended to forget they had Lazarus installed, the icon means people won't forget.  

* We were a bit worried about the privacy considerations for people who had forgotten that Lazarus was installed - or had had it installed for them, the icon makes it impossible for them to forget about it

... but more recently we have discovered a large number of problems with injecting the icon, it can get annoying, it doesn't *always* work, and we're working on a way to overcome the above issues without requiring an icon to appear next to each form field you start editing



## Does Lazarus save all the text I type?

Almost! But there will always be a few exceptions, because there are so many different kinds of web-form out there, and web developers keep coming up with new wrinkles for us to work around.  We're actively working to support unusual kinds of form, so if you find somewhere where Lazarus doesn't work, then please let us know. We're unlikely to ever support Java or Flash based forms, but fortunately almost everyone uses HTML5 instead these days, so you are unlkely to run into many of them.

## Is Lazarus secure?

As secure as you want it to be.

All saved data is stored locally on your PC. If you set a Lazarus password, then that data is encrypted using RSA/AES hybrid encryption before being stored in the database.


## I forgot my password!

You can reset your password in the options panel. To protect your security and privacy your encryption password is not actually stored anywhere, so unfortunately you will not be able to recover your old form data after changing your password.

## I need some help with Lazarus!

Use our GitHub page to ask questions, report bugs, request more features or tell us what you think of the program. We're happy to hear from our users and to help them when needed.

 

 
