# Setting up and using the Systran Translate API
This API is the seventh translate API supported by WorldwideChat. Has a 14-day full-access free-trial with reasonable pricing, and its translations are quality. Especially ideal for somebody who does not want to go with a classic AWS/Azure/Google backend.

Setting up this API is easy. First, create an account at [systransoft.com](https://www.systransoft.com/free-trial/). 

Next, click on the ```My Account``` tab after clicking on the top-most right button (a person in a circle):

![](https://github.com/dominicfeliton/WorldwideChat/blob/main/wiki/Systran-Translate-Setup/Systran-My-Account.png)

Finally, scrolling down on the ```My Account``` page will allow you to create the API key you need for this plugin:

![](https://github.com/dominicfeliton/WorldwideChat/blob/main/wiki/Systran-Translate-Setup/Systran-Create-Key.png)

Once you've obtained this API key, you can move on to enabling the translator with /wwcc.

## Enabling Systran in WorldwideChat
_**If you do not want to use /wwcc, you can add these values manually:**_

Go to the WorldwideChat plugin folder on your Minecraft server, and open `config.yml`. 
Scroll down to this section:

`  useSystranTranslate: true `

`  systranAPIKey: ` (<---- Paste your Systran API key one space after the colon.)

Make sure that _**ONLY**_ `useSystranTranslate` is set to `true`. Multiple translators cannot be enabled.

And finally, restart your Minecraft server or reload the plugin.