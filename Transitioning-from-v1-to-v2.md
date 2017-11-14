_This page is a work in progress._

# Transitioning from v1 to v2

Version 2 of the distill template introduced some breaking changes to the article document structure. 
This page is intended to help you transition an article that was written to target version 1 of the template to one targeting version 2.

## Renamed tags
For consistency all tags in version 2 begin with a `d-` prefix. 
The footnote tag `dt-fn` has been renamed `d-footnote`.
  
## New markup structure

`d-article` is no longer the only top-level tag. 
By convention we suggest moving your `h1` and optional subheading into a new `d-title` top level element.
Your subheading which used to be an `h2` should become a `p` tag.

## New `frontmatter` tag

Frontmatter has moved into a `script` tag within a `d-front-matter` tag. It is no longer written in YAML but in JSON. 

```
<d-front-matter>
  <script id='distill-front-matter' type="text/json">{
    "title": "Why Momentum Really Works",
    "description": "Although \" extremely useful for visualizing high-dimensional data, t-SNE plots can sometimes be mysterious or misleading.",
    "published": "Jan 10, 2017",
    "authors": [
      {
        "author":"Chris Olah",
        "authorURL":"https://colah.github.io/",
        "affiliation":"Google Brain",
        "affiliationURL":"https://g.co/brain"
      },
      {
        "author":"Shan Carter",
        "authorURL":"https://shancarter.com/",
        "affiliation":"Google Brain",
        "affiliationURL":"https://g.co/brain"
      },
      {
        "author":"Ludwig Schubert",
        "authorURL":"https://shancarter.com/",
        "affiliation":"Google Brain",
        "affiliationURL":"https://g.co/brain"
      }
    ],
    "katex": {
      "delimiters": [
        {"left": "$$", "right": "$$", "display": false}
      ]
    }
  }</script>
</d-front-matter>
```