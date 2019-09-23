EJS: templating language that lets you generate HTML markup with plain JavaScript

<%= tagline %> : syntax for using ejs to manipulate/create html

You can also write js into your html, ex, a foreach loop:

<h2>Loop</h2>

<ul>
    <% drinks.forEach(function(drink) { %>
        <li><%= drink.name %> - <%= drink.drunkness %></li>
    <% }); %>
</ul>
...

ejs is often spread out across multiple ejs files when creating html, head.ejs, header.ejs, and footer.ejs are some examples, these are called partials

