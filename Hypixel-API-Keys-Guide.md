## Quick Start
If you need detailed steps, read [the next section](#signing-into-the-dashboard).

1. Log in to the [Hypixel Developer Dashboard](https://developer.hypixel.net/)
2. Generate a development key
3. Click on the green copy button to the right
4. Go to overlay and click on the box where it says "Click to paste API key"
5. You're done!  
**OPTIONAL STEPS:**
6. Click the "Create App" button and the create a Public API Key. Fill out the input fields. Do not type anything generic, anything that violates Hypixel's policy, or anything that mentions that the key is for an external application - it will likely be rejected. It will probably be approved if you write about "a small project" that you are working on.
7. Paste the key into the overlay settings. You may have to use your Development Key until your Personal Key gets approved.

## Signing into the dashboard

The [Hypixel Developer Dashboard](https://developer.hypixel.net/) is where you can manage all of your projects and API keys. A Hypixel Forums account is required, so you may need to create one. If you already have an account, click the "Log In" or "Open Dashboard" button. If you don't, follow these steps to create an account:

1. [Open the account registration page](https://hypixel.net/register)
2. Fill out all of the required information. Remember to pick an appropriate username because it will be linked to your Minecraft account, and choose a strong password because it protects sensitive information.
3. Verify your email by following the instructions sent to your email
4. Link your Minecraft account using one of the two following methods:
    1. Join the Hypixel Minecraft Server and run the command `/linkaccount`. If you click on the link in chat, the Forums website should open and your account will be linked.
    2. If you cannot join the server for some reason, such as being temporarily banned, join the server `forums.hypixel.net`. Paste the code that is displayed into [the account linking page](http://hypixel.net/link-minecraft/), and then click "Link account"
5. Sign in to the dashboard with the Forums account you just created

## Creating an API Key

Once you have access to the Developer Dashboard, click on the "Create API Key" button. This will generate a development key and will allow you to apply for a permanent key.

| Development Key | Personal Key | Production Key |
| :-: | :-: | :-: |
| 300 requests/5 minutes | 300 requests/5 minutes | 600 requests/5 minutes |
| Expires after 24 hours | Permanent | Permanent |
| Generated instantly | Requires review | Requires URL and extensive review |

Click on the "Create App" button located at the top-right corner (it will only work if you have an active development key). Select the "Personal" option unless you need the higher rate limit and have a website that you can use for verification. When filling out the details, avoid writing something too generic or something against Hypixel's policy. Do not say that it is being used for an overlay, or it will get rejected with a response along the lines of "Keys cannot be used for third-party applications. If you want to use one, contact the developer and tell them to migrate to our new dashboard". Here is an example application:

`Personal Discord Stat Bot`
```
The API key will be used to run a small Discord bot in a private server that checks the statistics of Hypixel players.
```
***The "URL" input field is optional**

After creating the key, make sure to copy it and save it somewhere safe because you won't be able to view it again. If you lose it, you can select the application in the dashboard and click the "Regenerate API Key" button to obtain a new one. If the application gets rejected, try again with a different name and description. Take their feedback with the rejection into account.

## Adding the key to the overlay

To add the key to the overlay, simply open up the overlay settings and scroll down to the "Hypixel API Key" setting. Clear the old key if there is one, then click on the button to paste the new key. You may have to use your development key until your application gets approved.

#
Guide compiled with love by [@CreationNation1](https://github.com/CreationNation1) and [@Chit](https://github.com/Chit132)