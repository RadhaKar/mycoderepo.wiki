# **Welcome to the Radha's Personal GitHub Profile wiki!**

***
### Building a stunning __README__ for a GitHub Profile.
Show off your projects and skills on GitHub with its hidden new feature--GitHub Profile READMEs!
If you visit other peoples Github profiles from time to time, you might have noticed recently that some people have some fancy pictures, descriptions dn stats in their profiles. These are the new Github Profile READMEs.They are kind of a hidden new feature and I will show you how to create one and how make it stand out using some cool tricks and tools! 

### How to Create Your Owm
Creating GitHub Profile README is simple, but you probably would not find it on your own. To create it, go to https://github.com/new same as when you want to create a normal repository, name the repository with your username in my case I named it as RadhaKar/RadhaKar. As soon as you type it in, it will be greeted with message telling you about this secret/special repository.

This is all you need to do to create, but I recommend setting the repository to private while you are working on your fancy README, as to not to show broken stuff in your profile.
You can also check☑️ _Initialize the repository with a README as it needs to be there for it to appear in your profile_. You can any other files like code, GIF's, pictures etc. Speaking of which...

### Make it Stand Out
Now we have a repository with README, but what about the content? You can include some information about yourself, your email, contact details and call it a day, but we can do better.
One thing I would add is to add a nice header file to make it look more personalized. You could include your name or job title in it, content is up to you. There are lots of examples of very nice creative headers.
Now how to add it into README? First, add the header picture to your repository, so that you have it hosted publicly. Next, include following line at the top of README.md:

[Header]
(https://raw.githubusercontent.com/`OWNER`/`REPOSITORY`/readme_header.png "Header")
(https://someurl.dev/)
This is just basic markdown that embeds picture. It also includes URL so that you can make the picture link to your personal website.

## GIF's and Emojis
Another way to make your README more interesting and fun is to add various GIF's or Emoji's. I personally like to add emoji's. The easiest way I found to get relevant emoji's is searching names on https://emojipedia.org/emoji and then looking up its HTML entity on https://www.fileformat.info/index.html. These HTML elements can be included in markdown and your browser should be able to render then just fine.

If emoji's are not enough for you and you want some movement into your READNE then you can also add GIF's. When adding GIF's you need actual .gif file hosted either right in your repository like the header picture or on an external website. Regardless of where it is hosted, you will include it using 
<img sec="https://rae.githubusercontent.com/`OWNER`/`REPOSITORY`/master/`GIF_NAME`.gif" width="30px">

There are a few HTML tags that can be used in GitHub markdown and <img> and image is one of them, This makes it easy to add images and GIF's.
