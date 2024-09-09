# Setting up and using the ChatGPT API 
This API is the eighth translator API supported by WorldwideChat. I don't think that ChatGPT needs much introduction, but it's the most popular and one of the first widely-used LLMs with over **100 million users**. Its latest iteration, `4o`, is extremely capable and cost-efficient. You can also go with `4o-mini` if you're on a tighter budget, but the quality of your translations may be significantly reduced.

With that said, let's get into it. First create an [account with OpenAI](https://platform.openai.com/signup/):
![](https://github.com/dominicfeliton/WorldwideChat/blob/main/wiki/Amazon-Translate-Setup/My%20access%20key%20quick%20link.png)

Once your account is made, you need to load your account with at least 5 USD. You can do that [on the Billing Page](https://platform.openai.com/settings/organization/billing/overview):
![](https://github.com/dominicfeliton/WorldwideChat/blob/main/wiki/Amazon-Translate-Setup/My%20access%20key%20quick%20link.png)

Once you've made an account, you need to generate an API key [on this page](https://platform.openai.com/api-keys):
![](https://github.com/dominicfeliton/WorldwideChat/blob/main/wiki/Amazon-Translate-Setup/My%20access%20key%20quick%20link.png)

You should now be all set! If the default 4o model does not work for you, you can see a list of all supported models here:
https://platform.openai.com/docs/models

Keep in mind that the model you pick MUST support Structured Outputs. You can find more info here: https://openai.com/index/introducing-structured-outputs-in-the-api/
