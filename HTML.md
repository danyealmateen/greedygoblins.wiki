# The structure of our page


## Navbar
Usually a  webpage has a  big strip across the top with a big heading, logo, and perhaps a tagline. This usually stays the same from one webpage to another. We choose to use an <ul class="navbar"> and links with </a> for "contact" and "about". and three <button>. One for rendering All Newsletters, one for rendering Top Headlines and one for "Dark/ Light Mode.


Links to the site's main sections; usually represented by menu buttons, links, or tabs. Like the header, this content usually remains consistent from one webpage to another — having inconsistent navigation on your website will just lead to confused, frustrated users. Many web designers consider the navigation bar to be part of the header rather than an individual component, but that's not a requirement; in fact, some also argue that having the two separate is better for [accessibility](https://developer.mozilla.org/en-US/docs/Learn/Accessibility), as screen readers can read the two features better if they are separate.

## Generated from  Javascript
Some layout and tags were created from javascript when the newspapers and nespapers headlines were rendered from the API.

* let articleDiv = document.createElement("div");

* articleDiv.setAttribute("id", "articleDiv");

* let topArticleDiv = document.createElement("div");

* topArticleDiv.setAttribute("id", "topArticleDiv");




 layout & taggar som behövs (vad som genereras från js också) & all inline css / script

## External CSS
When a browser reads a style sheet, it will format the HTML document according to the information in the style sheet. We choose to use external CSS because with an external style sheet, we could change the look of an entire website by changing three files that were conectited to each html-file. In that way we wouldn't destroy or interfere with each outers styling with the outers in the team.

Each HTML page must include a reference to the external style sheet file inside the <link> element, that we put inside the head section.


