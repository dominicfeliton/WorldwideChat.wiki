# Setting up and using the Google Translate API
The Google Translate API is the second API to be supported by WorldwideChat, and may be more accurate than Watson.

Warning: This tutorial may become a bit confusing when covering billing, as I myself would prefer not to pay for the Google Translate API and therefore am unsure of anything beyond what I have written here. If you want less confusing billing, use Watson. 

## Creating a Google Account
First, [go to this page about Google Cloud Translation.](https://cloud.google.com/translate/docs/setup)
Next, after reading a little about the API, click on the blue "Go to the project selector page" button. Sign in with a valid Google account.

Once you've done this and agreed to the Terms of Service pop-up, you should be greeted with the Google Cloud Platform homepage:
![](https://github.com/dominicfeliton/WorldwideChat/blob/main/wiki/Google-Translate-Setup/Blank%20Google%20Cloud.PNG)

Press the blue "Create Project" button on the right side of your screen. Call it whatever you would like, and if you have an organization, set your location appropriately.
![](https://github.com/dominicfeliton/WorldwideChat/blob/main/wiki/Google-Translate-Setup/New%20Google%20Cloud%20Project.PNG)

After pressing the create button, it may take a minute for your project to appear. Once it does, you'll be greeted with something like this:
![](https://github.com/dominicfeliton/WorldwideChat/blob/main/wiki/Google-Translate-Setup/New%20Google%20Cloud%20Project%20Homepage.PNG)

## Setting up Billing Info
Scroll down until you see the "Getting Started" tab with a little graduation cap. Under this tab, press "Explore and enable APIs."
![](https://github.com/dominicfeliton/WorldwideChat/blob/main/wiki/Google-Translate-Setup/Explore%20And%20Enable%20APIs.PNG)

You should be taken to a page titled "APIs and Services." Click on the blue "+ Enable APIs And Services."
![](https://github.com/dominicfeliton/WorldwideChat/blob/main/wiki/Google-Translate-Setup/Enable%20APIs%20and%20Services.PNG)

Now, search for the term "Translation" and click on the entry that says "Cloud Translation API." Press the blue "enable" button to enable Google Translate support for your project. (If you don't have one already, you may now have to associate billing information with your Google account.)

## Getting your API Key
Go to [this](https://cloud.google.com/docs/authentication/api-keys) page and follow its instructions for getting your API key.

#### When you're on this page, please choose API Key (NOT OAuth client ID OR Service account):
![](https://github.com/dominicfeliton/WorldwideChat/blob/main/wiki/Google-Translate-Setup/Google%20Cloud%20API%20Key%20ONLY.PNG)

## Enabling Google Translate in WorldwideChat

**_If you do not want to use /wwcc, you can add these values manually:_**

Go to the WorldwideChat plugin folder on your Minecraft server, and open `config.yml`.
Scroll down to this section:

`  useGoogleTranslate: true `

`  googleTranslateAPIKey: ` (<---- Paste your API key one space after the colon)

Make sure that _**ONLY**_ `useGoogleTranslate` is set to `true`. Multiple translators cannot be enabled.

And finally, restart your Minecraft server or reload the plugin.
