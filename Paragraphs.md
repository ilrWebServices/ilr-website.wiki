# Paragraphs Module
Notes for ILR's use of the Paragraphs Module to provide flexible web components to page builders and authors
## Introduction
The main project page is at https://www.drupal.org/project/paragraphs

Once installed, the Paragraphs module allows us to use a new type of field (the _paragraph_ type) that can contain one or more _paragraphs_, which are instances of one or more fields grouped together to make up a structured chunk of content. _Paragraph bundles_ define the structure of these _paragraphs_. 

It might help to think of these terms like this: _paragraph bundles_ are to _paragraphs_ as _content types_ are to _nodes_, and, just as you can add many nodes to a site, you can add many paragraphs to a field of type paragraph.

You can use a paragraph field wherever you would use any kind of field, e.g., content types, entity forms, fieldable media types, etc.

Paragraphs (individual instances of paragraph bundles) are used to build web components, which are self-contained indivisible chunks of content, e.g., simple paragraphs, images, videos, image or video with a caption, button, pull quotes, promos, etc. 

These chunks of content are meant as single instances that are added to pages and are not meant to be reused on multiple pages. When a page is deleted, this content goes with it. It is possible to define a paragraph bundle that points to reusable content (e.g., via a block reference); so one paragraph instance based on such a bundle could be used to point to reusable content, but the instance itself is not mean to be reused and will be deleted when the page it lives on is deleted.

Paragraphs lets us give contributors flexibility in how they build a page. For any paragraph field, it's possible to limit what paragraph bundle types are allowed. This lets us still manage where certain web components can be added to support specific content strategies and avoid chaos and sprawl.

## Creating paragraph fields and paragraph bundles
### Managing field definitions with the Features module 
ILR uses the Features module to manage the definition and configuration of content types, fields, and settings. At the same time, we encourage field reuse to keep the total number of fields in our site to a minimum. Since different features use shared fields, managing those fields in individual features would create unwanted dependencies between those features. To solve this problem, we have a single feature whose sole purpose is to manage all field definitions (though not their instances). This feature is called ilr_field_bases.

Our use of Paragraphs will generate a significant number of fields, or reuse of existing ones. To manage these, we should follow the same process we have been using. New fields created in our use of paragraphs should be added to the ilr_field_bases feature as they are created and any deployments of new paragraph fields or bundles will require that the ilr_field_bases feature be reverted on production as part of the deployment.

Note: Paragraph bundles are not fields. They are Drupal entities created by the Paragraphs module and have their own table in the database. We will manage them with the Features module, but should not do so by adding them to the ilr_field_bases feature.

### Naming conventions
There is no need to adopt a naming convention that explicitly marks fields in paragraph bundles as paragraph fields. (e.g., there's no need to name the basic WYSIWYG text block many of our bundles will use as something like para_wysiwyg). This would just create confusion since it is our intention to share fields between paragraphs and non-paragraphs uses.

#### Bundle fields
When naming fields used in paragraphs, it would be good to keep them as generic as possible, since they are the non-semantic building blocks of all components: e.g., good names might be purely type driven, like _text_, _wysiwyg-text_, _an-image_, _a-video_, _a-url_, _a-block-reference_, etc. 

#### Bundles
On the other hand, names for paragraph bundles themselves should be functional and as semantic as possible; e.g., _basic-paragraph_, _single-image_, _single-image-with-caption_, _diptych-with-caption_, _typographic-promo_, _block-reference_, etc.

Even though we may reuse a generically named field (such as _text_) in many different bundles, its contributor-visible label can be tailored on a bundle-by-bundle basis; e.g., imagine reuse of the field _text_, with various labels such as _Video title_, _Image caption_, _Button text_, etc.

#### Paragraph fields
Paragraph fields added to entity definitions such as content types and entity forms should be named to reflect their role within those entities. For example, in a content type named _Experience Report_, there might be a paragraph field named _Story_ or _Report_. 

As a contributor adds paragraphs to this field based on bundle types, the labels on the fields contained within those paragraphs will display as defined in the bundles. It is not possible to over-ride these labels at the paragraph field level or the content type level, so it's important to choose names that make perfect general sense within the bundle and make no assumptions about where the bundle might be used and for what more specific purpose.

## Workflow as of 12/21/2015
We've created a branch named _paragraphs_ to use as a platform to build out our first paragraph bundles and content types that use them. This branch is accessible at http://branch-paragraphs.ilr.featuretest.org/

Anyone can use the Drupal GUI on that branch to create content types, paragraph bundles, and paragraph fields. 

Any developer that wants to pull this work down to their local development environment to work on styles or functionality, or to featurize the newly created assets, can do so as follows:

* Checkout the paragraphs branch and pull the latest changes.
* From Drupal's root folder (/docroot), run `../bin/sync-featuretest -e branch-paragraphs` to pull down the database from featuretest so that you will have the latest GUI-based work on content types, paragraph bundles, and fields.
* Do your work.
* When ready, push new commits to Github - they will be further pushed to featuretest.

**Do not rebase the _paragraphs_ branch!** This will cause numerous problems the next time you push. If there are updates that we want to integrate from the master branch, it should be merged into the paragraphs branch rather than rebased.
