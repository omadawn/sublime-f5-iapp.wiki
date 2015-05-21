# F5 iApp plugin for Sublime Text 2 #

## About ##
Sublime Text 2 plugin for iApps Template development

Supports different syntaxes for editing the implementation, presentation and macro sections separately.

## Syntaxes ##
Official documentation for F5's iApps framework [can be found on devcentral](https://devcentral.f5.com/wiki/iApp.HomePage.ashx) this wiki will primarily cover specifics about syntax which are either missing or confusing in the actual documentation. Beyond that only a cursory overview of the iApps framework will be provided.

[Implementation](/omadawn/sublime-f5-iapp/wiki/Implementation-Syntax)

[Presentation (APL)](/omadawn/sublime-f5-iapp/wiki/APL-Syntax)

[Macro](/omadawn/sublime-f5-iapp/wiki/Macro-Syntax)

## Completion ##
Snippets have been created for the implementation and presentation syntaxes. 

For example if you start to type 'choice' a completion suggestion
```choice                                  choice...```
will pop up. 

Hit enter to accept it and then modify or delete the default values.

## Installation ##

Open up a command line in the Packages/ folder of your Sublime user folder and grab a copy of the code:

### For MacOS ###
```
cd ~/Library/Application\ Support/Sublime\ Text\ 2/Packages/
git clone https://github.com/bitwisecook/sublime-f5-iapp.git F5-iApp
```

### Windows ###
```
cd someone tell me where the Packages folder is on Windows so I can update this. -Aaron
git clone https://github.com/bitwisecook/sublime-f5-iapp.git F5-iApp
```
You can replace the destination folder 'F5-iApp' with whatever you'd like but Sublime text recommends you don't use the word Sublime (though I haven't seen any issues with it yet.)

## Known Issues ##

### Implementations Syntax ###
Not all keywords included

### APL Syntax ###
Pretty much all keywords accounted for (except for the mysterious 'group.')
Rather odd choices made in which tags are assigned to certain things. I.E. parameters like default are classified as a control keyword (if,while,switch and the like are traditionally control keywords.) where they should be a parameter or variable or something else but I don't know how to modify the color coding rules yet.

### Macro Syntax ###
Only a cursory effort has been made for Macro syntax so far. Basically it's the F5 'tmsh scripting' syntax definition cloned from TCL and slightly updated.

### HTML Help ###
HTML help syntax is not included. Not sure if there's a good reason to ever include it. It is a subset of HTML.