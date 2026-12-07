# balcioglu-ahmet.github.io
Personal website

## Adding news

Each news item is one file in `_news/`, named `YYYY-MM-DD-short-name.md`. The date comes from the filename; the body is the (Markdown) text:

```
---
---
New preprint: [Paper title](https://arxiv.org/abs/...).
```

The homepage shows the 5 most recent items; `/news/` shows all of them.

From the terminal:

```
bin/news "New preprint: [Paper title](https://arxiv.org/abs/...)."   # dated today
bin/news -d 2026-10-01 "Gave a talk at ..."                          # specific date
bin/news -p "..."                                                    # also commit and push
```

From the browser: on GitHub open the `_news` folder → *Add file* → *Create new file*, and use the format above.
