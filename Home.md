# F5 iApp plugin for Sublime Text 2 #

## About ##
Sublime Text 2 plugin for iApp syntax highlighting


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


Welcome to the sublime-f5-iapp wiki!
   # All real APL keywords
    #(string|password|choice|editchoice|multichoice|table|row|message|section|optional|text|include|define)
    # And sometimes Y... I mean... and sometimes group (only within the context of define)