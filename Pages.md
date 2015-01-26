## Description

Using for work with static pages: displaying, editing using dashboard crud.

## Entity

* id - entity primary key
* title - title page
* alias - unique alias for SEO URL
* text - page text
* keywords - meta keywords
* description - meta description
* created - created timestamp
* updated - last updated timestamp
* authorId - last edited user id

## Usage

Each existing static page can by reached by routing: <br/>
```PHP
http://site.url/[alias].html
```