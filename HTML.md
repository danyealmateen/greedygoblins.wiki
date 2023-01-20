# The Structure


## Navbar
Usually a  webpage has a  big strip across the top with a big heading, logo, and perhaps a tagline. This usually stays the same from one webpage to another. We choose to use an <ul class="navbar"> and links with </a> for "contact" and "about". and three <button>. One for rendering All Newsletters, one for rendering Top Headlines and one for "Dark/ Light Mode.

The content on th navbar remains consistent from one webpage to another — having inconsistent navigation on our website would otherwise just lead to confused, frustrated users. 

```html
<ul class="navbar">
      <li><a href="index.html">Home</a></li>
      <button id="renderArticles">Render All Newsletters</button>
      <button id="renderTopHeadlines">Render Top Headlines</button>
      <button id="buttonForMode">Dark/Light mode</button>
      <li><a href="./html/contact.html">Contact</a></li>
      <li><a href="./html/about.html">About</a></li>
</ul>
```

## Main Content
A big area in the center will be generated from javascript when clicking either the button "Rendering All Newsletters" or the button "Rendering Top Headlines" that contains most of the content of a our webpage, for example,  the newsletters or top headlines you're reading.

## External CSS
When a browser reads a style sheet, it will format the HTML document according to the information in the style sheet. We choose to use external CSS because with an external style sheet, so we could change the look of an entire website by changing three files that were conectited to each html-file. In that way we wouldn't destroy or interfere with each outers styling with the outers in the team.

Each HTML page must include a reference to the external style sheet file inside the <link> element, that we put inside the head section.

```html
<link rel="stylesheet" href="CSS/style.css" />
```
## Generated from  Javascript
Some layout and tags were created from javascript when the newspapers and newspapers headlines were rendered from the API:

```javascript
let articleDiv = document.createElement("div");

articleDiv.setAttribute("id", "articleDiv");

let topArticleDiv = document.createElement("div");

topArticleDiv.setAttribute("id", "topArticleDiv");

```
