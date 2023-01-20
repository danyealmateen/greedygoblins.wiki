# The Design

We aimed for a responsive and modern design for the user. We therefore fokused on updating and creating the necessary UX that allows the front end to create the interface. In the navbar on the homepage we create a button called "Render All Newsletters" that will render alla newslatters and a button called "Render Top Headlines" that will render only the headlines.



## Arguments for choosing mobile version and why it is superior - mobile first: 

1. Mobile internet usage has surpassed desktop usage in 2016.
2. People have spent more and more time on the internet from mobile ends.
3. Early in 2012, smartphone sales have overtaken PC sales.

We used boostrap in the html-file to fix the responsiveness:

```html
 <link
      rel="stylesheet"
      href="https://cdn.jsdelivr.net/npm/bootstrap@4.3.1/dist/css/bootstrap.min.css"
      integrity="sha384-ggOyR0iXCbMQv3Xipma34MD+dH/1fQ784/j6cY/iJTQUOhcWr7x9JvoRxT2MZw1T"
      crossorigin="anonymous"
    />
```

## Why using flexbox?

The reason we choose to use flexbox is because we wanted to lay a collection of items out in one direction or another. As you lay out your items you want to control the dimensions of the items in that one dimension, or control the spacing between items. 

```css
  display: flex;
```
## Specific Mockups

Figma is great for mockups because it allowed us to quickly iterate on our designs. With Figma’s real-time collaboration feature, we could get feedback from each other in our team in real time, which speeded up the design process, altough sometimes it didn't work.

By creating the mockup with Figma it was easy, quick to iterate on designs, and produces realistic prototypes.

## Margins 

We set the margin to auto since if you apply auto margins to a flex item, that item will automatically extend its specified margin to occupy the extra space in the flex container, depending on the direction in which the auto-margin is applied.

Then we set the margin to 0 because of browsers using different default stylesheets so we wanted to use a "reset stylesheet".


## Content

We wanted to keep the overall design clean and easy to scan. For that we used plenty of white space and kept the most important information at the top of the page so that it is always visible and accessible to users. A clean design is easy to navigate, and users can find what they’re looking for more easily. In addition, clean websites should load quickly and are easy to use on mobile devices, because they are designed with simplicity. 

In general, a clean website design means avoiding clutter and unnecessary additions. We achieved this by:

* We stick to a limited color palette and used fonts that are easy to read
* Avoided overloaded or confusing animations and graphics.
* Sometimes, less is more, so keep your layout simple and easy to navigate and avoid overloaded or confusing animations and graphics.

By following these rules, we hope we created a clean, minimalist website that is both easy to use and visually appealing.  

```css
#renderArticles,
#buttonForMode,
#renderTopHeadlines {
  border: 0;
  padding: 10px;
  font-size: 15px;
  border: 1px solid black;
  margin: 15px;
}

#renderArticles:hover,
#buttonForMode:hover,
#renderTopHeadlines:hover {
  background-color: white;
  color: black;
}
```
