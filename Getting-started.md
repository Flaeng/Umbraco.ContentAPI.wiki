# Getting started

## External Resources

I recommend you view Dylan Beattie's talk "The Rest of ReST" from NDC Sidney (link below)

https://www.youtube.com/watch?v=g8E1B7rTZBI

## After installation

After installing the package i recommend exploring the API by calling the root request (if you already have created document types and content).

The root request gives you a links object of all the objects in your solution and can be accessed at: /api/contentapi

The response should look something like this:

[/images/root-request-response.png]

/api/contentapi/contentPage



# Quick Reference

## How to get by url

/api/contentapi/[contentType]?filter=url eq [URL]

Example:
/api/contentapi/contentPage?filter=url%20eq%20/products/product-category-1/

## Creating your navigation

Get every node of contentType where level is equal to 2
/api/contentapi/[contentType]?filter=level eq 2

/api/contentapi/contentPage?filter=level%20eq%202

or 

Get every node of contentType where level is less than 4
/api/contentapi/[contentType]?filter=level lt 4

/api/contentapi/contentPage?filter=level%20lt%204
