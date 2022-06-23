# Prismic
We use Prismic as a headless CMS. A headless CMS is a content management system (CMS), only used for back-end purposes, built from the ground up to make content accessible and maintainable. Prismic is supported for lots of frameworks as Next.js & Vue.js, but is also be used with an express server or even just vanilla javascript. In our case, we use it in combination with an express server.

We use Prismic to retrieve the stories and images from. The images are linked to the stories. This is the structure of all the stories:<br>
<img width="25%" alt="Schermafbeelding 2022-06-21 om 10 22 38" src="https://user-images.githubusercontent.com/70577898/174752624-5f87c7b2-fe26-4337-a1e7-78454f60feec.png">


For more information how to use Prismic click [here](https://prismic.io/docs/technologies/express-overview_)

# Activity diagram

<img width="870" alt="Screenshot 2022-06-23 at 14 36 21" src="https://user-images.githubusercontent.com/70900763/175299907-c2e60419-7442-44c0-b0a1-ce5c66d7947b.png">

# Service worker
The service worker checks whether the user has an internet connection. When a request is made, the service worker stores the 'CORE_ASSETS' in the browser's cache memory 'v3'. The CORE_ASSETS contains the offline page and the styling file. This allows the service worker to still show the offline page with associated styling when there is no internet connection. 

If there is internet connection, the service worker caches the rendered content in 'html cache'. If the user later returns to de SPA without internet, he can see still the pages he has already visited.

<img width="783" alt="Screenshot 2022-06-23 at 14 31 03" src="https://user-images.githubusercontent.com/70900763/175299015-e70a6101-c603-426c-80e5-f23536a9cc8e.png">

# NPM Body-parser
Body-parser is a middleware to parse the body of an incoming
request. It parses the body into JSON so I can use the data more
easily. That data is now available under the ‘req.body’ property. It
returns an object with the data. This can be sent to Nodemailer.

# NPM Nodemailer
To use Nodemailer you need a view things in your code:
- A specific app-password for google account. Nodemailer
cannot log in with the password you use to log in on your
google account. You must create one for it in settings.
- A transporter: in this variable you tell Nodemailer what
service you are working with.

<img width="340" alt="Screenshot 2022-06-23 at 15 38 59" src="https://user-images.githubusercontent.com/70900763/175312862-ef752fd6-e3b1-4a23-8df1-8d5f1139a2a9.png">
 
- Info: a variable where you tell Nodemailer how the email has to be set up.

<img width="449" alt="Screenshot 2022-06-23 at 15 39 24" src="https://user-images.githubusercontent.com/70900763/175312958-59c497af-2543-467f-aaa6-ba517a58a57f.png">

- Function to send an email with the info you have declared before.

<img width="449" alt="Screenshot 2022-06-23 at 15 39 48" src="https://user-images.githubusercontent.com/70900763/175313037-6502211e-7fa5-461b-acfe-b50d9d803c80.png">

# NPM Multer
Multer is a middleware for handling the enctype ‘multipart/form- data’. The uploaded files are stored in the ‘req.files’ property.

<img width="631" alt="Screenshot 2022-06-23 at 15 42 46" src="https://user-images.githubusercontent.com/70900763/175313704-c5fa356b-6728-4084-8815-42a2f5cdf581.png">

