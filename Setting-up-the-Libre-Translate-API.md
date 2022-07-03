# Setting up and using the Libre Translate API
This API is the fourth translate API supported by WorldwideChat. It's perfect for people who want to avoid major tech giants such as Google and Amazon, and is often completely free. 

Setting up this API is extremely straightforward. Because API keys are rarely required by this API (it is usually free, depending on what instance you use), you can simply copy the instance's URL and set the api key to "none". 

## List of (some) Libre Translate Websites
URL |API Key Required|Payment Link|Cost
--- | --- | --- | ---
[libretranslate.com](https://libretranslate.com)|:heavy_check_mark:|[Buy](https://buy.stripe.com/3cs4j3a4u4c8d3i289)| [$19 / month](https://buy.stripe.com/3cs4j3a4u4c8d3i289), 80 requests / minute limit
[libretranslate.de](https://libretranslate.de)|-|-
[translate.argosopentech.com](https://translate.argosopentech.com/)|-|-
[translate.api.skitzen.com](https://translate.api.skitzen.com/)|-|-
[libretranslate.pussthecat.org](https://libretranslate.pussthecat.org/)|-|-
[translate.fortytwo-it.com](https://translate.fortytwo-it.com/)|-|-
[translate.terraprint.co](https://translate.terraprint.co/)|-|-
[lt.vern.cc](https://lt.vern.cc)|-|-

_This table was copied from https://github.com/LibreTranslate/LibreTranslate/edit/main/README.md_

## Enabling Libre Translate in WorldwideChat
_**If you do not want to use /wwcc, you can add these values manually:**_

Go to the WorldwideChat plugin folder on your Minecraft server, and open config.yml. 
Scroll down to this section:

`  useLibreTranslate: true `

`  libreAPIKey: ` (<---- Paste your libre API key one space after the colon. If you do not have one, type "none" (without the quotes).)

` libreURL: ` (<---- Paste your libre url one space after the colon. For example, if I'm using libretranslate.de, I would type "https://libretranslate.de" (without the quotes).)

Make sure that _**ONLY**_ `useLibreTranslate` is set to `true`. Multiple translators cannot be enabled.

And finally, restart your Minecraft server or reload the plugin.
