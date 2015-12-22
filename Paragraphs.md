# Paragraphs Module
Notes for ILR's use of the Paragraphs Module to provide flexible web components to page builders and authors
## Introduction
The main project page is at https://www.drupal.org/project/paragraphs

Once installed, Paragraphs allows us to use a new type of field that can contain one or more "bundles".

Paragraph bundles are collections of one or more fields. The fields can be of any type. These collections of fields are used to build web components, which are self-contained indivisible chunks of content, e.g., simple paragraphs, images, videos, image or video with a caption, button, pull quotes, promos, etc. 

These chunks of content are meant as single instances that are added to pages (nodes) and are not meant to be reused on multiple pages. When a page is deleted, this content goes with it. One bundle type could be a block reference, so one of these single-use bundles could be used to point to a reusable block element, but the bundle itself is not mean to be reused.

Paragraph fields can be configured to allow contributors to add one of more paragraph of any one of a list of allowed paragraph bundle types. This gives contributors flexibility in how they build a page.

## Creating paragraph fields and paragraph bundles
We are already using the 