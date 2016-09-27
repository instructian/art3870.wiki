1. Download the [FLEXGRID VERSION](http://foundation.zurb.com/sites/download.html/#customizeFoundation) Foundation and the Zurb font.

2. Select and download a custom font and converted using [the web font generator](https://www.fontsquirrel.com/tools/webfont-generator) at Font Squirrel and include in your page (HTML BOOK pgs. 277-278)

3. Configure your master stylesheet with the @import command (HTML BOOK pgs. 395)

4. Set up a folder for stylesheets, images, fonts, labs and projects
<pre>home
     |- index.html
     |- stylesheets
            |- foundation.css
            |- fonts.css
            |- main.css
      |- fonts
            |- superfont.ttf
      |-images
            |- me.jpg
</pre>
5. Draw a grid layout for your homepage using the **\<div class="row">** tag to create sections 
<pre>
|Landing Page         |
|---------------------|
|Get Attention!       |
|USER: Is this for me?|
|USER: Does it work?  |
|USER: What is it?    |
</pre>
6. Begin coding your grid layout using \<div> tags  - The documentation is here http://foundation.zurb.com/sites/docs/flex-grid.html
<pre>
\<div class="row">
  \<div class="small-2 large-4 columns">...\</div>
  \<div class="small-4 large-4 columns">...\</div>
  \<div class="small-6 large-4 columns">...\</div>
\</div>
\<div class="row">
  \<div class="large-3 columns">...\</div>
  \<div class="large-6 columns">...\</div>
  \<div class="large-3 columns">...\</div>
\</div>
</pre>
7. Change the \<div> tags to more semantics tags such as \<header> \<footer> and \<article> to optimize your SEO (HTML BOOK pgs. 479-486) and [HTML5 outline](https://developer.mozilla.org/en-US/docs/Web/Guide/HTML/Using_HTML_sections_and_outlines) . Check out this documentation for **[Content Sectioning](https://developer.mozilla.org/en-US/docs/Web/HTML/Element#Content_sectioning)**

7. Now customize your site using CSS based on your design.

8. Once you have completed your work upload everything to ada.csueastbay.edu and github.com

#####ADDITIONAL RESOURCES:
[Foundation Coding Resource](http://foundation.zurb.com/sites/resources.html)