#####Images

######To add an image to the screen:
- select __image__ placeholder from left sidebar, then drag and drop it just about anywhere

---
To upload new image file (jpg, png, gif) from your local storage:

  - double click on image placeholder in editor work area (if you have any), upload window opens

or
  - click on _Upload_ in image properties window

or
  - open Files in left sidebar and click _upload file_ area or _select files_ button


then
  - select image file to upload and click _Open_ (Chrome, Firefox) or _Choose_ (Safari)

Images are placed in assets/img directory (if exists), or current directory (selected in file manager).

---
######To change existing image:

- select image in brix.io editor work area
- image properties window opens
  - click on image thumbnail to set ````<img src>````

  or
  - type in path and filename of image file in _src_ field

  or
  - click on button with _dot circle_ icon, next to the src field: file manager opens
  - double click on image file in file manager

Image properties to change in properties window:
_src, responsive, shape, alt, media_.


![Image properties window](https://github.com/brixioapp/doc/blob/master/img/brix_img_01.gif)

---
######To set or change background image:
- select element to modify
- in left sidebar, brick properties, click _Styles_ to expand

then
- type in location of image file in _background-image_ field using css syntax
````css
 url('URL')|none|initial|inherit;
````

  <sup>location 'URL' should be relative to the css file, or full web location</sup>

or
- click on button with _dot circle_ icon, next to the _background-image_ field: file manager opens
- double click on image file in file manager

__Important note:__

Example:
````css
body {
    background-image: url('assets/img/background.jpg');
}
````

- CSS code with _background-image_ for ````<body>````element, like in sample above, is added to your default css file __only__ if you have an element selector already defined in your css file. (````body {}```` in this case. The same applies for  ````#id```` or ````.class````).
- Otherwise style-auto.css is added to main directory with proper selector and properties.
