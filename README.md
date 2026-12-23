# character-pages

## API

## How paging works

What does ?page= in the URL do?
This allows you to load directly into a specific page. however the instructions were not included in the js so right now the page only reloads the first page despite calling out a specific page because let page = 1; is hard coded.

What does your page variable do when someone clicks Next?
This loads the next page in order

How does your code know there are 42 pages, and how do your buttons stop at the ends?
Becuase this was called out in the prevButton.disabled = page === 1;
nextButton.disabled = page === totalPages; portion of the js.

## Live site

https://el-veloz85.github.io//character-pages/
