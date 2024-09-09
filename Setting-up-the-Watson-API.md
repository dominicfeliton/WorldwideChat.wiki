# **DEPRECATED!**

# **THIS TRANSLATOR IS DEPRECATED. PLEASE CONSIDER USING AN ALTERNATIVE OPTION.**

# Setting up and using the Watson API
The Watson API is the first API to be supported by WorldwideChat, and has the best free plan.

## Creating an IBM Account
First, [create an IBM Cloud account.](https://cloud.ibm.com/registration)
Next, go to [this link](https://cloud.ibm.com/catalog/services/language-translator) and create a Language Translator instance.
![](https://github.com/dominicfeliton/WorldwideChat/blob/main/wiki/IBM-Setup/Creating%20a%20Translator%20Instance.png)

Once you've done this, go to [cloud.ibm.com/resources](https://cloud.ibm.com/resources). Sign in if necessary.

At this point, you should be at the picture below. Click on Services, then select Language Translator-XX.
![](https://github.com/dominicfeliton/WorldwideChat/blob/main/wiki/IBM-Setup/Selecting%20the%20New%20IBM%20Instance.PNG)

## Enabling Watson Translate in WorldwideChat
_**If you do not want to use /wwcc, you can add these values manually:**_

Go to the WorldwideChat plugin folder on your Minecraft server, and open config.yml.
Scroll down to this section:

`  useWatsonTranslate: true `

`  watsonAPIKey: `

`  watsonURL:`


Copy paste the information in the following picture from the Watson Instance to your `config.yml`:
![](https://github.com/dominicfeliton/WorldwideChat/blob/main/wiki/IBM-Setup/Getting%20the%20Credentials.PNG)

Make sure that _**ONLY**_ `useWatsonTranslate` is set to `true`. Multiple translators cannot be enabled.

And finally, restart your Minecraft server or reload the plugin.
