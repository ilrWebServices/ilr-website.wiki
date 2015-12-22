# Paragraphs Module
Notes for ILR's use of the Paragraphs Module to provide flexible web components to page builders and authors
## Introduction
The main project page is at https://www.drupal.org/project/paragraphs

Once installed, the Paragraphs module allows us to use a new type of field (the _paragraph_ type) that can contain one or more _paragraphs_, which are instances of one or more fields grouped together to make up a structured chunk of content. _Paragraph bundles_ define the structure of these field groupings. 

It might help to think of these terms like this: paragraph bundles are to paragraphs as content types are to nodes, and, just as you can add many nodes to a site, you can add many paragraphs to a field of type paragraph.

You can use a paragraph field wherever you would use any kind of field, e.g., content types, entity forms, fieldable media types, etc.

Paragraphs (individual instances of paragraph bundles) are used to build web components, which are self-contained indivisible chunks of content, e.g., simple paragraphs, images, videos, image or video with a caption, button, pull quotes, promos, etc. 

These chunks of content are meant as single instances that are added to pages and are not meant to be reused on multiple pages. When a page is deleted, this content goes with it. It is possible to define a paragraph bundle that points to reusable content (e.g., via a block reference); so one paragraph instance based on such a bundle could be used to point to reusable content, but the instance itself is not mean to be reused and will be deleted when the page it lives on is deleted.

Paragraphs lets us give contributors flexibility in how they build a page. For any paragraph field, it's possible to limit what paragraph bundle types are allowed. This lets us still manage where certain web components can be added to support specific content strategies and avoid chaos and sprawl.

## Creating paragraph fields and paragraph bundles
We are already using the 