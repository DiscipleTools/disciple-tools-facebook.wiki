Welcome to the disciple-tools-facebook wiki!

In order to get contacts and conversations from Facebook we need to create a Facebook app. This app will be the bridge between Disciple.Tools and your Facebook page.

Usually Facebook apps need to go through a review process. But since this is hard to implement for Disciple.Tools and only 1 person will be using the app we can keep it in development mode. The user who will sign in needs to be the app creator or an admin added to the app.

Being in development mode has it's own limitations, but at the current time this works for the contact synchronisation. Unfortunately Facebook can at any time change their api or limit access.

Let start the creation progress: go to: https://developers.facebook.com/apps
Click the Create App button


![](https://github.com/DiscipleTools/disciple-tools-facebook/blob/master/includes/assets/add_new_app.png)

What do you need your app to do?

Select your option and click continue

![](https://github.com/DiscipleTools/disciple-tools-facebook/blob/master/includes/assets/create_an_app.png)





You can name the app "Disciple.Tools integration


![](https://github.com/DiscipleTools/disciple-tools-facebook/blob/master/includes/assets/integration.jpg)

You should be on the "Add a Product screen." Click Set Up on the "Facebook Login" box

![](https://github.com/DiscipleTools/disciple-tools-facebook/blob/master/includes/assets/fblogin.png)

Choose the Other option

![](https://github.com/DiscipleTools/disciple-tools-facebook/blob/master/includes/assets/login_type.png)

On the left click settings under Facebook Login

![](https://github.com/DiscipleTools/disciple-tools-facebook/blob/master/includes/assets/other_type.png)

In the Valid OAuth Redirect URIs field add: http://localhost/dt/wp-json/dt_facebook/v1/auth

![](https://github.com/DiscipleTools/disciple-tools-facebook/blob/master/includes/assets/oauth_redirect.png)

Save Changes

![](https://github.com/DiscipleTools/disciple-tools-facebook/blob/master/includes/assets/save_changes.png)

Click Settings on the left (right under Dashboard) and then Basic. In the App Domains box put: http://localhost/dt

![](https://github.com/DiscipleTools/disciple-tools-facebook/blob/master/includes/assets/app_domain.png)

Scroll down. Click Add Platform.

![](https://github.com/DiscipleTools/disciple-tools-facebook/blob/master/includes/assets/add_platform.png)

Choose Website.

![](https://github.com/DiscipleTools/disciple-tools-facebook/blob/master/includes/assets/platforms.png)

In "Site URL" put: http://localhost/dt

![](https://github.com/DiscipleTools/disciple-tools-facebook/blob/master/includes/assets/site_url.png)

Save Changes

![](https://github.com/DiscipleTools/disciple-tools-facebook/blob/master/includes/assets/save_changes.png)

In Settings > Basic: Get the APP ID and the APP SECRET

![](https://github.com/DiscipleTools/disciple-tools-facebook/blob/master/includes/assets/app_ids.png
)


Enter the APP ID and the APP SECRET in on the first tab and click Login with Facebook



![](https://github.com/DiscipleTools/disciple-tools-facebook/blob/master/includes/assets/login.png)

Hit continue on this page:

![](https://github.com/DiscipleTools/disciple-tools-facebook/blob/master/includes/assets/confirm_login_1.png)

And then press OK:

![](https://github.com/DiscipleTools/disciple-tools-facebook/blob/master/includes/assets/confirm_login_2.png)

Add your email address so the Integration can let you know if there is an issue. Click Save Email

![](https://github.com/DiscipleTools/disciple-tools-facebook/blob/master/includes/assets/save_email.png)

Check Sync contacts next to the pages you want to set up to import contacts from

![](https://github.com/DiscipleTools/disciple-tools-facebook/blob/master/includes/assets/sync_contacts.png)

Click Save Pages Settings

![](https://github.com/DiscipleTools/disciple-tools-facebook/blob/master/includes/assets/save_pages_settings.png)

Enter the APP ID and the APP SECRET in on the first tab and click Login with Facebook
Privacy Policy URL is required


![](https://github.com/DiscipleTools/disciple-tools-facebook/blob/master/includes/assets/login.png)

Hit continue on this page:

![](https://github.com/DiscipleTools/disciple-tools-facebook/blob/master/includes/assets/confirm_login_1.png)

And then press OK:

![](https://github.com/DiscipleTools/disciple-tools-facebook/blob/master/includes/assets/confirm_login_2.png)

Add your email address so the Integration can let you know if there is an issue. Click Save Email

![](https://github.com/DiscipleTools/disciple-tools-facebook/blob/master/includes/assets/save_email.png)

Check Sync contacts next to the pages you want to set up to import contacts from

![](https://github.com/DiscipleTools/disciple-tools-facebook/blob/master/includes/assets/sync_contacts.png)

Click Save Pages Settings

![](https://github.com/DiscipleTools/disciple-tools-facebook/blob/master/includes/assets/save_pages_settings.png)


This will make sure Disciple.Tools looks for new contacts every 5 minutes

Wordpress will try to do this on it's own, but can sometimes go long periods without checking for updates. Uptime Robot makes sure the checks happen often.

Sign up for a Uptime Robot Account
Once logged in. Click Add New Monitor


![](https://github.com/DiscipleTools/disciple-tools-facebook/blob/master/includes/assets/ur_add_new.png)

Monitor type: HTTP(s)
Friendly Name: Facebook Cron
Url: http://localhost/dt/wp-json/dt_facebook/v1/dt-public/cron
Monitoring Interval: 5 mins

![](https://github.com/DiscipleTools/disciple-tools-facebook/blob/master/includes/assets/ur_fields.png)

Click Create Monitor

![](https://github.com/DiscipleTools/disciple-tools-facebook/blob/master/includes/assets/ur_save.png)

