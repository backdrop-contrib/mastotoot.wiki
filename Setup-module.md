After installation the module has to set up.

Fist you have to set up a Mastodon Application with an access token:

![mastodon-app-setup](https://user-images.githubusercontent.com/842066/233641372-7720189f-b8d3-44a9-af3a-67daf858d19c.png)

**Application name** can be anything you want, it will get displayed next to the date.

Required permissions:

- read:accounts
- read:statuses
- write:statuses

Save, then open again and copy "Your access token".

Now switch to your Backdrop CMS site, logged in as admin:

![module-settings](https://user-images.githubusercontent.com/842066/233642735-4a559deb-1976-4339-970f-9074947c0ddf.png)

**Instance URL** and **Access token** are required and should be self-explaining.

If you actually want the module to do something, choose a "Content type for toots", the rest is optional.

Hint: when still testing, it might make sense to switch the "Toot visibility" setting to unlisted or private.