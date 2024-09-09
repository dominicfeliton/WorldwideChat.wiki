# Setting up and using the Azure Translate API
This API is the sixth translate API supported by WorldwideChat. It has (from my testing) a very quick response time and a generous free tier. The quality of its translations are also well above average.

Setting up this API is not too tricky. First, create an account at [azure.microsoft.com](https://azure.microsoft.com/en-us/free/). 

Next, click on the ```Create a Resource``` button when greeted with this page on login:

![](https://github.com/dominicfeliton/WorldwideChat/blob/main/wiki/Azure-Translate-Setup/Azure-Create-Resource.png)

Afterwards, search for ```Translator``` and click on the service with the Blue icon made by Microsoft. If you're prompted with ways to use the service, choose the 12-month free trial option.

![](https://github.com/dominicfeliton/WorldwideChat/blob/main/wiki/Azure-Translate-Setup/Azure-Translator-Search.png)

Finally, press the ```create``` button. Once you're on this page, simply choose a region close to your server and a unique name + resource group (you can click through the rest:)

![](https://github.com/dominicfeliton/WorldwideChat/blob/main/wiki/Azure-Translate-Setup/Azure-Create-Review.png)

To find your API key, click on the hamburger (3 horizontal lines) in the top left, followed by ```Dashboard```:

![](https://github.com/dominicfeliton/WorldwideChat/blob/main/wiki/Azure-Translate-Setup/Azure-Dashboard-Hamburger.png)

Click on your Translator service until you get to this screen, where you can then click on ```Click here to manage keys```:

![](https://github.com/dominicfeliton/WorldwideChat/blob/main/wiki/Azure-Translate-Setup/Azure-Translator-Keys.png)

You can use either key 1 or key 2 for WorldwideChat.

## Enabling Azure in WorldwideChat
_**If you do not want to use /wwcc, you can add these values manually:**_

Go to the WorldwideChat plugin folder on your Minecraft server, and open `config.yml`. 
Scroll down to this section:

`  useAzureTranslate: true `

`  azureRegion: ` (<---- https://azuretracks.com/2021/04/current-azure-region-names-reference/ Find your region under the ```Name``` column)

`  azureAPIKey: ` (<---- Paste your Azure API key one space after the colon.)

Make sure that _**ONLY**_ `useAzureTranslate` is set to `true`. Multiple translators cannot be enabled.

And finally, restart your Minecraft server or reload the plugin.