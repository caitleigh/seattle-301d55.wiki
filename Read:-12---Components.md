## EJS Partials 

NATIVE TO EJS 

Used for navbar or footer (something thats reusable and stays static) 

Partials are like functions, they make large websites easier to maintain since you don't have to go and change a piece of text on every page its on. You'll have reusable bundles of code in a file instead. 


you'll create a file name for what you want to create a partial for (ex: navbar.ejs) which will contain only the HTML for the navigation bar 

file path -- views/partials/navbar.ejs

On your our files that need the navbar, we can use the partial we created in navbar.ejs. To do so you will use 
<%-include(PARTIAL_FILE)&> where the partial file is relative to the template you use it in. 

example:

    <body>
        <div class="container">
            <%- include('partials/navbar') %>
            <div class="jumbotron">
                <h1>All about Node</h1>
                <p class="lead">Check out our articles below!</p>
            </div>

 

