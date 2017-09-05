CodePin is a code editor for HTML, JavaScript, and CSS, and is designed to help people 
teach, learn, and create the web *with* the web.  Because it uses a forked version
of Brackets, much of what you can do is the same as for [using the desktop Brackets editor](https://github.com/adobe/brackets/wiki/How-to-Use-Brackets).  Below are descriptions of some of the less-obvious features.

*NOTE: if you find the following animations too small to read, you can open all of the images below in full-size by right-clicking and viewing them on their own.*

## Tutorials

Because CodePin is geared toward teaching and learning, it allows you to bundle a `tutorial.html` file
along with your project.  When a project has a `tutorial.html` file, it will get an extra option to switch
in the inline preview between a live view of the current document and the tutorial.  Being able to "pin"
the tutorial is helpful so you can read a complex set of instructions and follow along in the editor.

For tutorial authors, your `tutorial.html` file can contain any valid HTML document and can use
both external and internal assets.  You could even have an iframe that shows documentation from some
other site. 

![Tutorials](https://raw.githubusercontent.com/CodepinIO/codepin.io/9736308aaf812e64d6ec7ab0c1495adfb938d085/tutorial.gif)

## Desktop vs. Mobile View

The inline preview can be switched from Desktop to Mobile mode, allowing you to see what your page would look
like at different sizes:

![Preview Modes](https://raw.githubusercontent.com/CodepinIO/codepin.io/wiki/preview-modes.gif)

## Themes

Brackets supports theming, and CodePin ships with the option to switch between a **Light Theme** and a
**Dark Theme**.  Your choice will be remembered between sessions.

![Themes](https://raw.githubusercontent.com/CodepinIO/codepin.io/wiki/themes.gif)

## Disable Line Wrapping

You can disable line wrapping by changing the toggle in the settings menu.

![Settings](https://raw.githubusercontent.com/CodepinIO/codepin.io/wiki/settings.png)

## Live DOM Highlighting

As you work in the editor, the preview will show a live representation of what you type. This includes
highlighting of DOM elements that correspond to the code under your cursor.  This feature works in
both HTML files, where it highlights the given element, and in CSS files, where elements that use the
current rule are highlighted:

![Live DOM Highlighting](https://raw.githubusercontent.com/CodepinIO/codepin.io/wiki/dom-lighting.gif)

## Inspector

The Inspector allows you to hover your mouse over elements in the preview, and see the associated code
that was used to make them in the editor.  It is useful for trying to understand how a page works, or
where exactly to make changes.  When the Inspector is enabled, move your mouse within the preview to highlight
elements and code, or click on a specific part of the page to turn off the Inspector and focus just on that code.

![Inspector](https://raw.githubusercontent.com/CodepinIO/codepin.io/wiki/inspector.gif)

## Disable Auto-Executing of JavaScript

Use the toggle in the settings menu to prevent JavaScript from running in your project.

![Disable Auto Executing](https://raw.githubusercontent.com/CodepinIO/codepin.io/wiki/disable-auto-executing.png)

## Inline Docs

You can get HTML and CSS documentation by using `Alt+K` or `⌥+K` (OS X) while your cursor is on top of an element or property:

![Inline docs](https://raw.githubusercontent.com/CodepinIO/codepin.io/wiki/inline-docs.gif)

## Inline Editors

You can view and edit other parts of your project (i.e., linked content from other files) by using Inline Editors.  Place your cursor over the keyword you want to apply the editor to, and press `CTRL+E` or `CMD+E` (OS X).  Inline Editors work differently depending on what you select:
* **HTML** - you'll see all the CSS that applies to the given element, across any number of CSS files
* **CSS** - you can use a graphical color picker when you place your cursor on a CSS color value
* **JS** - you'll see the definition of whatever method, variable, etc you have selected.  HINT: you can use `CTRL+J` or `CMD+J` (OS X) to jump to its definition instead

![Inline Editors](https://raw.githubusercontent.com/CodepinIO/codepin.io/wiki/inline-editors.gif)

## Colour Palette extraction for images

This allows you to easily see what colors are used in any image. Drag an image into your file tree, and click on it. CodePin will automatically pull out many of the prominent colors used in the image and show you their hexadecimal codes.

![Colour Palette](https://raw.githubusercontent.com/CodepinIO/codepin.io/wiki/colour-palette.png)

## File Tree Operations

You can create, delete, and rename files and folders by **right-clicking** the file tree:

![File Tree Operations](https://raw.githubusercontent.com/CodepinIO/codepin.io/wiki/file-tree-operations.png)

You can also move files to different folders by right-clicking the file you want to move, and choosing “Move To…”.

## Markdown to HTML and LESS to CSS conversion

If you create *.markdown or *.md files, CodePin will automatically create HTML files to go with them, so that the browser will render them. CodePin will do the same for a limited subset of LESS files. It works the same way: any file.less will automatically create file.css, which will be autogenerated from the LESS file.

In both cases CodePin watches files in the browser filesystem, so you don't even need to change a setting or push a button for the HTML and CSS files to be created.  Also, if you update those files, the generated files will also get refreshed. 

## Upload Images (or other individual files)

You can upload one ore more files (you can't upload a folder, but see below for how to work with `.zip` files), and have them get added to your current project's filesystem.  Drag a file or files to the file tree or editor and drop.  NOTE: the preview area is *not* a drag-and-drop target for uploading files.  You can also use the `Upload Files` dialog box.  Uploaded file size is capped, currently at 3M.

*TIP: if you need to use a secure (i.e., `https://`) version of a resource (script, image, stylesheet, font, ...) and can't find one, you can drag it into your project and host it from securely as part of your published project.*

