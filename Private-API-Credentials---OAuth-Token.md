# 1. Base setup (required for using the addon)
You need to use the extension to generate an new OAuth token.  
1. From Kodi, go to : **Settings - Login** and select **Get OAuth Token**
2. Visit the URL : https://twitchaddon.page.link/Z1iP
3. Log in with your Twitch account
4. In the next browser window click on the **Authorize** button which is located at the bottom of the screen
5. The OAuth token will be displayed. Enter this code in **Settings - Login - OAuth Token** of the Twitch Kodi Addon
6. Since it’s a personal code connected to your Twitch account do not share it with anyone!

To avoid having to type everything manually you can also edit the `settings.xml` file in [userdata](https://kodi.wiki/view/Userdata#Location_of_the_userdata_folder)/addon_data/plugin.video.twitch
```
<setting id="oauth_token_helix">paste_oauth_token_here</setting>
```

Source:  
Article with the process : https://www.kodi-guide.com/twitch-kodi-addon/  
Commit with the new parameter : https://github.com/anxdpanic/plugin.video.twitch/commit/1211f2dee50c63c54ebe29f7925e8a937828515b



# 2. Enabling additional features
The following steps are required to enable **subscriber / Twitch Turbo** benefits (Ad-free viewing) and a few minor features (e.g. following/unfollowing channels)

To obtain your **Private API Credentials - OAuth Token** you will have to extract it from the web page cookie (This is **not** the OAuth token generated in the previous step!). 

1. Go to twitch.tv and log in

2. a) **Chrome**:
    - Right click anywhere, click `Inspect`, and go to the `Application` tab. Under `Storage` - `Cookies` - `https://www.twitch.tv` there should be a post called `auth-token`

   b) **Firefox**:
    - Right click anywhere, click `Inspect element`, and go to the `Storage` tab. There should be a post called `auth-token`

3. Copy that `auth-token` value and enter it in **Settings - Subscriber and Turbo Benefits**
4. This token also is personal and should not be shared with anyone!
5. OAuth Client ID should not be changed under most circumstances

To avoid having to type everything manually you can also edit the `settings.xml` file in [userdata](https://kodi.wiki/view/Userdata#Location_of_the_userdata_folder)/addon_data/plugin.video.twitch
```
<setting id="private_oauth_token">paste_oauth_token_from_the_web_here</setting>
```

Sourced:  
https://github.com/anxdpanic/Twitch-on-Kodi/issues/461#issuecomment-552670340  
https://github.com/anxdpanic/Twitch-on-Kodi/issues/461#issuecomment-555186911  