## Lazarus works but not on one particular site or form?

We try hard to get Lazarus to work everywhere, but occasionally websites do "special" things to their HTML based forms (not looking at anyone in particular *cough* *Facebook* *cough*) and Lazarus doesn't know enough about how the form works for it to be able to tell when a form has been sent to the server, or to know when it's safe to save your data.

If you find that Lazarus works fine on most places but fails on a particular form or webpage then please let us know so we can put it on our to-do list.

## Lazarus used to work but it doesn't anymore?

Two possibilities are a conflict with another extension that is preventing Lazarus from working, or that your local database has somehow been corrupted.


## Resolving extension conflicts?

The easiest way to test this is to disable all your other extensions and then restart your browser (force quit if you are using a Mac). Then head over to the test page and see if the form will save and restore correctly.

If it does then, re-enable your extension one at a time (restarting the browser after enabling each extension) until the test form fails to work.

Then get in touch with us and tell us:

* The name and version number of the conflicting extension (preferably with a link to an install page for it)
* The name and version number of Lazarus
* Your browser version (eg Google Chrome 21.0.1155.2 dev-m)
* Your operating system (eg Windows 7 x64 sp1)


That will help us recreate the problem. If we can recreate it then we have a chance at fixing it.

If the test page still fails to work after disabling all of your other extensions and restarting the browser then one possibility is that your database has become corrupted.


## Where does Lazarus keep the saved data?

Lazarus saves all its form information inside an SQLite database located in your browser's profile folder:

For Google Chrome this is:

* Windows 7: C:\Users\{username}\AppData\Local\Google\Chrome\User Data\Default\databases\chrome-extension_loljledaigphbcpfhfmgopdkppkifgno_0
* Ubuntu: ~/.config/chromium/Default/databases/chrome-extension_loljledaigphbcpfhfmgopdkppkifgno_0
* Mac OSX: ~/Library/Application Support/Google/Chrome/Default/databases/chrome-extension_loljledaigphbcpfhfmgopdkppkifgno_0

For Firefox (all OSs):

* Locate your profile folder
* find the lazarus3.sqlite file


## What to do if your local database becomes corrupted?

In very rare occasions the local database can become corrupted. In these cases there's not a lot we can do short of manually removing the database and starting over. For now, if you've sure it's not an extension conflict then you'll need to:

* Locate your Lazarus database
* Close any open browser windows (the database cannot be removed when the browser is running)
* Rename the database file (just add ".bak" to the filename)
* Restart your browser

A new blank database should be rebuilt, and Lazarus should start working again


