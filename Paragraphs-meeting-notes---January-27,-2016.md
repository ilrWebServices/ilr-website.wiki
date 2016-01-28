Paragraphs / design meeting  
Wednesday January 27, 2016 2:00 - 3:30

Who's here  
   Nathan, Tim, John, David, Caroline; Aaron on the phone

Purpose of the meeting  
   John: wants to know what we're doing so he can do the styles  
   Tim: determine a naming strategy for paragraphs

The above isn't what we ended up talking about, though.

***

Update the next day, Thursday January 28, 2016:  
During scrum we agreed that we will drop "text with image" and instead have a par. bundle that just contains an image. We talked a little bit about bundles that could hold "image with callout (including a callout that's a quote)", "just callout", and asides in general. For now, we won't create any of these three, but will think about the best approach, and create something when it's actually needed. It might be needed for experience reports if there's a callout of some sort, but no image to go with it.

***

Back to the original meeting notes:

Discussion: What is the difference btwn text with image, image with caption, and any others.

Clarification about why we have text with image.  Do we want to be able to style it differently from just text or just an image?  Decision - we DON'T need text with image.

David: How contributors approach what goes on the page, e.g. for experience reports

Have we agreed that we won't wrap text around images?  With a horizontal image?  What about with a vertical image? We need to be open to other alternatives.

Images as asides - a portion of the page that could be skipped, could be like a "sidebar" but doesn't have to be on the side.

How will it display for mobile?  Not a problem - can just use full width, at least for horizontal images.

Use CSS to deal with large screens to not let the image take over the whole screen?

We'll need a way to know whether images are landscape or portrait - we don't get that automatically.  Could be as basic as asking the user to specify as part of the bundle.

John can style the image using classes attached to the content type and the paragraph bundle, so the same image field can be used everywhere.

What can we do to prevent media being added to the wysiwyg text field?  User education vs. removing it altogether?  What about the use case where there's a small image or icon that should be embedded into the text.  Let's start by removing it altogether, and see if that's a problem for our users / contributors.

David:  Don't let design and layout drive content; do it vice versa. This is what John has already been doing.

Consider a page like this which embeds photos of the fellows:  
https://www.ilr.cornell.edu/worker-institute/about/fellows  
We should really provide a non-wysiwyg way for Prerna to create content like this.  
John: Keep pages like this consistent, we should have just one way for how we present lists of people with photos.  
Then there's this:  
https://www.ilr.cornell.edu/labor-dynamics-institute/people/postdoctoral-fellows-and-visitors

Conversation btwn David and John about what the ILR people at the top want from our site - contemporary vs. traditional.  David assures us that except for some older faculty, contemporary is what's wanted.  John suggests ways to introduce color as a way to break up content on pages, use as accent, etc, but would need to be applied across the whole site.

Discussion: Approaches to making a page with a lot of text more engaging.  Need to consider how large the headings will be if the font size is bumped up.  Is the text size already big enough?  The audience for a page is happy to read the content as is, e.g. experience reports.

David had to leave at 3:00.

We continued with discussion about what paragraph bundles to build, but would like to confer with David before proceeding.  Tomorrow, not next week.  Aaron can be part of it from Corning usually, but has few opinions.  We do like to incorporate his technical expertise though.

Some technical discussion between John and Aaron.

Aaron had to leave at 3:15.

Near future:  
   exactly what bundles do we need  
   naming conventions  

Adjourned at 3:30