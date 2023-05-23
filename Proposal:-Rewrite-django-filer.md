**django-filer** is a fundamental part of the django-CMS ecosystem and even used outside of it. Its origins date back until 2009 and one does not have to be a Django expert to recognize its age. I was part of this project since 2013 and contributed a few features, for instance high resolution support for retina displays, SVG and WebP support. Lately I was asked by my team to improve the functionality for copying and moving files, but it turned out that this would be quite a difficult task. Reason is that unfortunately **django-filer** has not been maintained well in a future proof way. I therefore would like to list a few legacies, and explain why this makes it so hard to maintain.

Some of the JavaScript files have been taken from existing libraries, but unfortunately only the minimized part. If you look at these files

* https://github.com/django-cms/django-filer/blob/master/filer/static/filer/js/libs/class.min.js
* https://github.com/django-cms/django-filer/blob/master/filer/static/filer/js/libs/dropzone.min.js
* https://github.com/django-cms/django-filer/blob/master/filer/static/filer/js/libs/fileuploader.min.js
* https://github.com/django-cms/django-filer/blob/master/filer/static/filer/js/libs/mediator.min.js

it is hard to impossible to maintain them. The unminimized versions that are not part of the project, and their originating projects are gone, unmaintained themselves or untrackable. In the case of `fileuploader.js` and `dropzone.js` these projects probably are unnecessary, because modern browsers can handle this way better and out of the box now.

That JavaScript code relies on jQuery version 1.11. Current Django version are shipped with jQuery 3.6. This means that we have to work with two different versions of jQuery and disable one in order to enable the other. This approach is quite error prone.

With this legacy, adding larger new features to **django-filer** became impossible, especially if they require code running in the browser.

But the server-side part also has some issues.

**django-filer** relies on [django-mptt](https://github.com/django-mptt/django-mptt) which states that it currently is unmaintained. But even if it would be maintained, the used algorithm is prone to race conditions and performs badly on writes if the tree gets too large. This is because all the nodes of the tree must be updated, whenever a node is inserted or deleted.

**django-filer** also relies on [django-polymorphic](https://github.com/django-polymorphic/django-polymorphic). Polymorphism currently is only used to distinguish between "normal" files and images. I assume that there was an intention to support more types of files, but it turned out that adding an additional model for each file type makes everything quite cumbersome. Therefore nobody implemented a model for PDF or Videos.

**django-filer** created it own Permission model. This probably is due to the fact, that in 2009 there wasn't anything equivalent. However, nowadays I would use Django's internal `Permission` model and add a layer to apply it per object. Unfortunately [django-guardian](https://github.com/django-guardian/django-guardian) isn't an option, because it can't handle trees.


### My proposal

Rewrite **django-filer** from scratch.

Use the `Folder` model as a starting point. Use [django-tree-queries](https://github.com/matthiask/django-tree-queries) to represent the tree of folders. It uses CTEs and hence is much faster and safer than django-mptt.
For files, use the `File` model as a starting point. Remove django-polymorphic and instead use proxy models to represent different file types. This avoids the 1:1 relation between the inheriting and the base class. Use a JSONField on each `File` object to store Meta-Data. This means that for instance, image specific meta data such as width, length, focal point, etc. are stored in JSON rather than in relational columns. It also allows to store EXIF data and other arbitrary data. By using [django-entanged](https://github.com/jrief/django-entanged) it also is possible to edit data in that JSONField.

**There will be a migration path.**

For the Javascript part handling the tree, I would propose [DnD Kit](https://docs.dndkit.com/api-documentation/context-provider#nesting). It is written in pure Typescript without external dependencies. React is required as a third party library. File uploading through drag & drop can be done without library. This only takes a [few lines of code](https://github.com/jrief/django-formset/blob/main/client/django-formset/FileUploadWidget.ts).

I will also remove all the popups and views using iframes and replace them against a standard HTML [Dialog](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dialog).

As a builder and JS-compiler I made good experience with [ESBuild](https://esbuild.github.io/). It can be started directly from npm and doesn't require any external builder such as Webpack, Grunt, Gulp or whatever. It can also handle SCSS. All extra client code will be written in TypeScript.

I believe that I can write such a library, but I would love to hear a commitment from the community, because a new version of **django-filer** only makes sense, if it is used as a replacement. I don't want to compete against the current version.
