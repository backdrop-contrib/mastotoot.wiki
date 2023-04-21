After installation the module needs to be configured.

First you have to set up a Mastodon Application with an access token:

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

You might want to make sure, the token actually works. To do so switch to the "Verify credentials" tab.
Hit the "Check" button. You should get a success message:

![verify-token](https://user-images.githubusercontent.com/842066/233644387-da0abc0f-5e6c-4eca-bcf6-b4939f84fccf.png)

In case of problems the next step depends on the error. The reason can be anything, like a typo in the URL, or or an outdated token.
Or possibly your Backdrop install isn't able to do HTTP request. Or possibly a problem with your instance.

The error displayed should help to narrow down the root cause and fix it.

If everything went fine, you can start to post on your site and automatically on your Mastodon instance (the whole Fediverse, actually).

This is what a result might look like:

![status-post](https://user-images.githubusercontent.com/842066/233646069-4b09b541-6cd2-4fa3-b38a-d6fb3247b135.png)

The first content line is the node title, followed by the shortened body text (the configured "Field for additional text"), followed by hashtags converted from Backdrop taxonomy terms, followed by the link to your node.

If you want a card as link (a fancy formatted link), you have to setup metatags on your Backdrop site.