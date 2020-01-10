# Introduction

Creating your own deck is a easy task, it requires minimum computer knowledge and can be easily done by anyone.

## File structure

Deck is just a zip file with images and json file. File structure looks like this:

```
DeckName/
│  data.json
├───images/
│   │ image.jpg
│   │ image2.jpg
│   │ etc...
```

# Building deck

## Create folders

1. First thing to do is to create deck folder. So right click on desktop or any other location and select `New Folder` and type in a deck name.
2. Open this folder and create a new folder inside called `images`. Do not name it differently!

## Import images

Next thing is to import images for your cards. Go to `images` folder and paste images there. Supported formats are JPEG, PNG, GIF, Animated GIF, WebP, Animated WebP, BMP, and WBMP

## Create `data.json` file

`data.json` is a file that contains questions, answers and images names.

Create new text file inside root folder (DeckName), open it in text editor of your choice (but don't open it in any kind of office document writer like MS Word. Just don't. You can use for example Notepad or Visual Studio Code). Save this file as `.json` extension.

## Basic schema of json content
```
[
  {
    "name": "Card 1 Answer",
    "path": "card_1_image_name.jpg",
    "description": "Card description"
  },
  {
    "name": "Card 2 Answer",
    "path": "card_2_image.jpg",
    "description": "Card description"
  }
]
```

File starts with 

`[` 

and ends with

`]`

`path` should contain name of image file with extension.

Single card content is written like that:
```
 {
    "name": "Card 2 Answer",
    "path": "card_2_image.jpg",
    "description": "Card description"
  }
```

Make sure to have a comma between two card contents and make sure NOT to have comma on last card content, look at Basic schema for reference

# Compress deck

After images import and `data.json` created, zip `DeckName` folder.

## Windows

Right click on folder -> Send to -> Compressed (zipped) folder

## Mac

Right-click on a file, folder, or files you want to zip and select “Compress Items”

## Linux

It depends on distro, but most likely: Right click on folder and `compress`


# Change zip extension

Right click on zipped folder, right click and rename from `DeckName.zip` to `DeckName.deck`

Windows hides extensions by default, to enable them Click the Start menu. ...
Type "folder options" (without the quotes). ...
A dialog box with the title "Folder Options" will appear. ...
Click to uncheck the box for "Hide extensions for known file types".
Click the "OK" button at the bottom of the dialog box.

# Import to application

Send file to your phone and open using `Select File` option or upload deck to some kind of data storage service and use url import in application.
