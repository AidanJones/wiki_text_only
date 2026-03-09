# wiki_text_only
Get only the text from a wikipedia page in a markdown format


Can you make a HTML/Javascript single file for "wiki_text_only". This is page that can go to a wikipedia url, parse the html and return the text only in a markdown format. 
I would like inline JavaScript and CSS in a single HTML file means the least hassle in hosting or distributing them.
Avoid React, or anything with a build step. The problem with React is that JSX requires a build step, which makes everything massively less convenient. I prompt “no react” and skip that whole rabbit hole entirely.
Load dependencies from a CDN. The fewer dependencies the better, but if there’s a well known library that helps solve a problem I’m happy to load it from CDNjs or jsdelivr or similar.
Keep them small. A few hundred lines means the maintainability of the code doesn’t matter too much: any good LLM can read them and understand what they’re doing, and rewriting them from scratch with help from an LLM takes just a few minutes.
See https://github.com/simonw/tools for a large number of examples.
