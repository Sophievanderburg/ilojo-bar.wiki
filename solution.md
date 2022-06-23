# final prototype

<img width="200" alt="Screenshot 2022-06-23 at 13 43 24" src="https://user-images.githubusercontent.com/70900763/175290940-e4c28ef1-fd7b-4638-b2da-e1a6bd833ad3.png">
<img width="200" alt="Screenshot 2022-06-23 at 13 53 03" src="https://user-images.githubusercontent.com/70900763/175292442-ab9354b8-695c-40f6-a2bd-4270daaafd4b.png">
<img width="200" alt="Screenshot 2022-06-23 at 13 53 14" src="https://user-images.githubusercontent.com/70900763/175292468-020e6d07-eac2-4d3d-8f31-df6c16864acc.png">
<img width="190" alt="Screenshot 2022-06-23 at 13 52 16" src="https://user-images.githubusercontent.com/70900763/175292344-a49df2b2-8b16-4ff5-8a69-0d35dc1bcba5.png">


<img width="2000" alt="Screenshot 2022-06-23 at 13 50 30" src="https://user-images.githubusercontent.com/70900763/175292064-d842399c-8445-47cf-9c97-8c453645908d.png">

## explanation prototype 

To give the user a good idea of ​​what the Ilojo Bar looked like, we made a gif of the 3D model that rotates slowly on the homepage. This allows people who have never seen the Ilojo Bar, for example, to get an idea of ​​what it looked like. When the user wants to know more about the Ilojo Bar, they can click on "go down in history".

We have made the choice to make a museum with photos as paintings. This gives more atmosphere and because we have placed the photos in chronological order, you also have the feeling of a timeline that we wanted. We don't immediately overwhelm the user with chunks of text, but with photos that already tell a story. By clicking "read the story" you get to the whole story behind the photo. Besides being able to view and read the stories, you can also submit a story yourself by clicking on the bookstand. This is a feature that Legacy so more stories can be collected about the Ilojo Bar, making it even more alive.

## Design choices  
- We have chosen calm colors that have a vintage look, because the Ilojo Bar itself is also very old and this gives it more of the atmosphere of the Ilojo Bar.

- We chose not to add too much nonsense, as the people in Nigeria don't have super good phones and 4g is quite expensive there.

- Our design is focused on mobile phones. This is the most used device in Nigeria. Many people there do not have a laptop or use it very little and when the people on the street want to have a look, this will also be on the phone. The application can also be used on a laptop.

## Progressive enhancement
On the send story page, we have added an extra confirm and an alert. We've done this so that people don't accidentally send their story before it's finished. The core functionality (sending your story) still works when the client side javascript fails. If the client side javascript works, the user experience is enhanced. This is what it looks like:
 


### Confirm

<img width="442" alt="Screenshot 2022-06-23 at 15 26 57" src="https://user-images.githubusercontent.com/70900763/175310119-5d227155-bea2-4f1c-a7f3-80ae88e44464.png">

### Alert

<img width="442" alt="Screenshot 2022-06-23 at 15 27 18" src="https://user-images.githubusercontent.com/70900763/175310181-9c3e9fa6-ccf5-4b59-9848-1087e925cfcb.png">

This also applies to observer. The Intersection Observer API provides a way to asynchronously observe changes in the intersection of a target element with an ancestor element or with a top-level document's viewport. This ensures that the long texts are easier to read for the user. The core functionality (reading the story) still works when the client side javascript fails. If the client side javascript works, the user experience is enhanced.


