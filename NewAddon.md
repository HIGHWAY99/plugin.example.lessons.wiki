# How easy is it to get a new copy of this addon to display with a new name?
* Pretty Easy!
* Download
* Unzip
* Make a new folder in \**addons**\ where addons are installed in XBMC / Kodi.
* Name this new folder something unique to the new addon, you want to make.  IE:  **plugin.video.newaddon**
* Copy the files (excluding any main folder created by the github inside the zip) to the new folder.
* Open **addon.xml** in notepad or some other text editor (or coding application).
* Change the addon id from **plugin.example.lessons** to **plugin.video.newaddon** or whatever you named the new folder when you made that.
* Next change the addon name from **[COLOR FFFFFFFF]Addon Example for Lessons[/COLOR]** to whatever you want it to show up as inside of XBMC.  Some people dont like color codes here, but you can use that if you really wish.  It's nice to usually not put the color code right at the start though unless it's just for yourself, or something super well used.
* Next change the **provider-name** from The[COLOR tan]Highway[/COLOR] to your nickname (a good idea to not use your REAL NAME here).
* Editing more in this file will be optional and can be done later depending on what adjustments you need made and/or information you want to provide.  Pay attention to the stuff at and around <provides> and <requires> as things may need adjusted there.
* Start (or Restart) XBMC / Kodi to get the list of addons and such updated.
* Look in the Video Addons list for the name of your addon, color coding can cause things to show up out of alphabetical order towards the front of the list if you have it at the start of the name or front of wherever in the list such as b list if you have **b[COLOR red]olt[/COLOR]**.
* From there, it's simply adjusting things as you wish to make the addon to do what you want it to do.  This is a good point to start studying how-to make an add-on do things, and research python and XBMC / Kodi documentation of syntax and usage.

