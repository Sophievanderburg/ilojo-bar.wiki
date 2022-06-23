## Product biography
[productbiography-ilojobar-gwen.pdf](https://github.com/Sophievanderburg/ilojo-bar/files/8966280/productbiography-ilojobar-gwen.pdf)<br>
[productbiography-ilojobar-sophie.pdf](https://github.com/Sophievanderburg/ilojo-bar/files/8968145/productbiography-ilojobar-sophie.pdf)

## Reflection

<details>
<summary>Reflection Gwen</summary>

<h3> Web App from scratch </h3>
<ul> 
<li> We have a loading state </li>
<li> We write consistent and efficient HTML, CSS and JS </li>
<li> We use an API, made with prismic </li>
<li> We retrieve the data and manipulate it </li>
<li> We convert it to structured html </li>
</ul>

<h3> CSS to the rescue </h3>
<p> I didn’t use a lot of new techniques, only scroll snap, but that wasn’t hard. I did use techniques I learned from CSS to the rescue, like animations, grid and before. </p>

<h3> Progressive Webapps </h3>
<ul> 
<li> We use serverside rendering </li>
<li> We use a service worker for an offline page </li>
<li> Made sure the performance is good </li>
</ul>

<p> If you want to read more about this, you can read our read.me. </p>

<h3> Browser technologies </h3>
<p> We use @support and fallback fonts and made sure we started with html and went bigger from there. </p>

<h3> Realtime web </h3>
<p> We didn’t use this because it’s a static site.  </p>

<h3> Human center design </h3>
<p> We didn’t really used this because the site is for a lot of people, but we did make sure it’s accessible on older devices and in English, so everyone can read it.  </p>

</details>

<details>
<summary>Reflection Sophie</summary>
<h3> :x: Web App from scratch </h3>
<p>I did not use anything of this course as we used NodeJS for serverside rendering.</p>

<h3> :heavy_check_mark: CSS to the rescue </h3>
<p>I tried to do as much code with CSS instead of JavaScript. For example, the menu I made, was with CSS only. We did not use the menu in the end, but it was something new I learned this semester.</p>

<h3> :heavy_check_mark: Progressive Webapps </h3>
<ul>
<li>Service worker: <br> I created a service worker to cache the visited pages.</li>
<li>Server side rendering: <br> We used NodeJS, Express & EJS to render the retrieved data into the pages.</li>
<li>Optimisation: <br> We used NPM packages as compression & express-minify. And we used lighthouse to make out webapp as good as possible.</li>
</ul>

<h3> :heavy_check_mark: Browser technologies </h3>
<ul>
<li>Can I Use?: <br> During this project, [aniuse.com](https://caniuse.com/) was our best friend. We made sure we checked every CSS feature we used. In case it was not supported everywhere, we used @supports.</li>
<li>@supports:<br> We used @supports in case the feature is not supported in certain browsers. In some cases we also used @support not, to make fallback code.</li>
<li>Progressive Enhancement:<br> On the send story page, we have added an extra confirm and an alert. We've done this so that people don't accidentally send their story before it's finished. The core functionality (sending your story) still works when the client side javascript fails. If the client side javascript works, the user experience is enhanced. This is what it looks like:</li>
</ul>

<h3> :x: Realtime web </h3>
I did not use any real time events, because it is a static page. It would be really cool if people could connect in real time,  but for now it was not the goal of the webapp.

<h3> :heavy_check_mark: Human center design </h3>
This project we worked in sprints of a week. Each week we iterated on our prototype and tested it with our students and teacher as the real target audience was not available to us during the project. We also implemented the basic accessibility features. 

tekst
</details>