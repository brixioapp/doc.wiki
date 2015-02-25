#### Introducing [customizer.io](http://customizer.io) platform to creators/authors of Bootstrap html templates.

> Your customers need a useful editor to customise your templates. Now you can supply the most appropriate tool: [customizer.io](http://customizer.io)

To take advantage of [customizer.io](http://customizer.io) you need to follow a few simple steps:
* think about all parts of template (html element, css class) that should be available to user for edit <sub>(see also: [brix.io bot](https://github.com/brixioapp/doc/wiki/Brixiobot))</sub>
* create xml profile for your template (you can use Generator or any text editor)
* make sure it works as expected
  * upload your project
  * add new file _brix-profile.xml_ to main directory and replace its content with xml code from Generator
  * open or reopen html file

>If you use _Save_ attribute to create sections, go to **Settings** and click **Create sections**. Reload html file and check auto-generation of sections.

Do not forget to include _brix-profile.xml_ in zip archive of your template.

Make over your template description with the information that there's an easy modification with [customizer.io](http://customizer.io). You can either use the links (pictures or text) from this site.

> ![https://app.brix.io/customizer/try.png](https://app.brix.io/customizer/try.png)
``````html
<a href="https://app.brix.io/customizer/product.ne?m=message&c=code">
  <img src="https://app.brix.io/customizer/try.png">
<a>
``````
 ![https://app.brix.io/customizer/product.ne?m=message](https://app.brix.io/customizer/customize.png)
``````html
<a href="https://app.brix.io/customizer/product.ne?m=message">
  <img src="https://app.brix.io/customizer/customize.png">
<a>
``````

---

###### Author's account
You can take over the project in editor, or sign up on page. You are not obliged to use [brix.io](https://brix.io) but it's free for template authors, thus you can bring into play the **Gallery** and **Try** function.

To employ **Gallery** or **Try** function:
* go to **Panel**
* upload your project
* click project **Settings**
* set _Available for Try_
* set project sharing in customizer.io Gallery (link to Marketplace, add to Templates Gallery)

###### Links:
* [Developer portal](http://customizer.io/developer.html)
* [Profile Generator](http://customizer.io/authors.html#more2)
* [Uploader](http://customizer.io/product.html)
* [Gallery]()
* [Authors - registration](http://customizer.io/about.html#author)
