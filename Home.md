Welcome to my website documentation! This documentation will be moved into the website structure in the near future. This area is just a stand in for now.

## How Does the Site Work?

The website works by utilizing MVC as a GET web service. All the pages you see are constructed dynamically using front end code (Backbone, jQuery) after issuing a number of GET requests to the back end. This means that all the data on my website is publicly accessible by any software capable for creating a GET request (browsers, apps, WPF, etc.)

## Why Is The Website Setup This way?

I manage my website database using my own personal tools. I have no need to hide data behind authentication. This makes a web service approach make sense. It also allows me to expand into mobile apps, without having to setup complicated access to my data.

##Are there currently any API call limits?

As of right now there are none, but I will be implementing a token system in the near future. The tokens will be available for distribution. It will give me a better idea of where my traffic is going. If I have an app using my webservice, I will easily be able to identify how much traffic is coming from mobile users.

## Where do I find a documentation for the API?

Right now it is in the [API section of the Github wiki](https://github.com/SergueiFedorov/SergueiFedorov-Personal-Website/wiki/API). I will however be moving it into the website itself once I build out the database tables and add the front end portion.
