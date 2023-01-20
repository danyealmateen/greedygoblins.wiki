# The Script

## The functions and the API
We've written a function that retrieves data from a really crappy API from NewsAPI. The API cannot be hosted to a third party such as Netlify or Github pages because they have blocked that function. Some on Stack Overflow are speculating that one has to pay for the service...somehow.

Beyond that, our Javascript is very basic. We retrieve data from the API - use certain parameters to render the data we want to display on the DOM. Then we have also used some Javascript for some event listeners for our buttons that render the data and to toggle between dark mode and light mode.

```javascript
let url =
  "https://newsapi.org/v2/everything?q=keyword&apiKey=d83b8fc981ee4157944ca434e8a4c295";

let urlForTopHeadlines =
  "https://newsapi.org/v2/top-headlines?country=us&apiKey=d83b8fc981ee4157944ca434e8a4c295";

function renderTopHeadlines() {
  fetch(urlForTopHeadlines)
    .then((response) => response.json())
    .then((data) => {
      console.log(data);
      data.articles.forEach((obj) => {
        topArticleDiv.innerHTML += `<h2>Title:</h2> ${obj.title}
        </br>
        <h2>Author:</h2> ${obj.author}
        </br>
        <h2>Content:</h2> ${obj.content}
        </br>
        <img src="${obj.urlToImage}"/>
        <h2><a target="_blank" href="${obj.url}">Click here for the full article</a></h2>
        </br>
        <hr>
        </br>`;
        document.body.appendChild(topArticleDiv);
      });
    });
}

//Renderar allting
function renderNewsPaper() {
  fetch(url)
    .then((response) => response.json())
    .then((data) => {
      data.articles.forEach((obj) => {
        articleDiv.innerHTML += `
        <h2>Title:</h2> ${obj.title}
        </br>
        <h2>Author:</h2> ${obj.author}
        </br>
        <h2>Content:</h2> ${obj.content}
        </br>
        <img src="${obj.urlToImage}"/>
        <h2><a target="_blank" href="${obj.url}">Click here for the full article</a></h2>
        </br>
        <hr>
        </br>
        `;
        document.body.appendChild(articleDiv);
        console.log(obj);
      });
      console.log(data);
    })

    .catch((error) => {
      console.log(error);
    });
}
```