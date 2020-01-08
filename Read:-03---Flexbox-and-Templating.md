# Handlebars
Handlebars is a templating engine that i simple to use. It allows you to separate the generation of HTML from the rst of your JavaScript to write cleaner code

## Add to your project
You can download the latest version or use a CDN-hosted version 

## Templates 
Once library is in place you can start writing templates. The recommended way to add templates to your pages is to add them in <script> tags with a special type. **The type attribute is important, otherwise the browser will attempt to parse them as JS**

## Expressions
Contains HTML and text mixed with Handlebar expressions. Expressions are wrapped in double or triple curly braces.

Expressions support nested values so you can easily access any data from a JS object  

## Context
The object where properties you include in curly braces are looked up including #each and #with so you can access the properties of the iterated object directly 

## Helpers
Handlebars _doesn't_ allow you to write JS directly within templates, but does give you helpers. These are functions that can be called from templates so you can reuse code and create more complex templates. To call a helper you use an expression -- {{helpername}} and you can also pass in parameters. 

## Block helpers
These are just like regular helpers, but have opening and closing tags. They can modify HTML and content they are wrapped around. They can be used to reuse functionality or create large bocks of HTML in a reusable way. These can be called by >> Handlebars.registerHelper()