**django-filer** is a fundamental part of the django-CMS ecosystem and even used outside of it. Its origins date back until 2009 and one does not have to be a Django expert to recognize its age. I was part of this project since 2013 and contributed a few features, for instance high resolution support for retina displays, SVG and WebP support. Lately I was asked by my team to improve the functionality for copying and moving files, but it turned out that this would be quite a difficult task. Reason is that unfortunately **django-filer** has not been maintained well in a future proof way. I therefore would like to list a few legacies, and explain why this makes it so hard to maintain.

Some of the JavaScript files have been taken from existing libraries, but unfortunately only the minimized part. If you look at these files

https://github.com/django-cms/django-filer/blob/master/filer/static/filer/js/libs/class.min.js
https://github.com/django-cms/django-filer/blob/master/filer/static/filer/js/libs/dropzone.min.js
https://github.com/django-cms/django-filer/blob/master/filer/static/filer/js/libs/fileuploader.min.js
https://github.com/django-cms/django-filer/blob/master/filer/static/filer/js/libs/mediator.min.js

it is hard to impossible to maintain them. The unminimized versions are not part of the project, and their originating projects are gone, unmaintained themselves or untrackable. In the case of `fileuploader.js` and `dropzone.js` these projects probably are unnecessary, because modern browsers can handle this way better and out of the box now.

