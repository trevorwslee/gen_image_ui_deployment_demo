# AI Image Generator Web UI `gen_image_ui` Deployment Demo

The app [`gen_image_ui`](https://hub.docker.com/r/trevorwslee/gen-image-ui) is a web UI for image generation with LLM / Stable Diffusion / Midjourney via **pay-as-you-go** APIs provided by WaveSpeed AI / platform.stability.ai / TTAPI.
This [GitHub project](https://github.com/trevorwslee/gen_image_ui_deployment_demo) is a deployment demo of `gen_image_ui` with Docker Compose, as well as some usage examples of `gen_image_ui` for AI image generation.


- [AI Image Generator Web UI `gen_image_ui` Deployment Demo](#ai-image-generator-web-ui-gen_image_ui-deployment-demo)
- [Deployment with Docker Compose](#deployment-with-docker-compose)
- [First Image Generation](#first-image-generation)
- [Image Generation History](#image-generation-history)
- [Generate Image Prompt Enhancement](#generate-image-prompt-enhancement)
- [Use Another LLM Model for Image Generation](#use-another-llm-model-for-image-generation)
- [Ideas for Image Generation](#ideas-for-image-generation)
- [Initialize Prompt By Asking LLM Question](#initialize-prompt-by-asking-llm-question)
- [Providing Reference Image](#providing-reference-image)
- [Upscaling Images](#upscaling-images)
- [Using Midjourney / Stable Diffusion  for Image Generation](#using-midjourney--stable-diffusion--for-image-generation)
- [Category Selection](#category-selection)
- [`Gen Image History` Layout](#gen-image-history-layout)
- [Feature Enabler -- LLM Chat Completions](#feature-enabler----llm-chat-completions)
- [UI for LLM Chat](#ui-for-llm-chat)
- [LLM Model Selection](#llm-model-selection)
- [UI for Paddle OCR (Local Deployment)](#ui-for-paddle-ocr-local-deployment)
- [Setting up Users](#setting-up-users)
- ["Owner" User](#owner-user)
- [Enjoy!](#enjoy)

![](imgs/20260619145209.png)

The demo will mostly demonstrate using the APIs provided by Wave Speed AI for image generation.
Hence, if you would like to follow along, I will assume that you also have an account with [Wave Speed AI](https://wavespeed.ai/).

Even if you follow along exactly, very likely, the image generation results of your own running of `gen_image_ui` will not be the same as shown here.
I believe this is the fun part of using AI for generating images -- the results might often be surprising and inspiring.

Indeed, this is the idea behind `gen_image_ui` -- to provide a web UI for you to have fun with AI image generation and to have fun with the surprising and inspiring results of AI generated images.

The features of `gen_image_ui` includes:
- Mechanism for turning simple image idea / text wordings into a detailed image generation prompt by simply clicking a button to enhance the original prompt (by LLM with "tools"). 
  * Since v.0.3.0, image input is supported, so that the result enhanced prompt can mimic the style / layout / compositions / elements of the input image.
- Options for coming up with initial prompt -- like `quote of the day` and even LLM answering of questions -- which you can use to further enhance it to be a detailed image generation prompt.
- Start off trying out image generation prompt with cheaper AI models, then if see fit, try out with other more expensive (and capable) AI models, like `nano-banana-2` / `nano-banana-pro`. 
- Persistance of image generation history
  * with short title given to the image generation prompt (by LLM) 
  * can be categorized / marked as "favorite" for keeping the history without being cleaned up
- LLM answering of questions integrated with LLM chat UI, with chat history support
- OCR with local Paddle OCR deployment, specifically, `PaddleOCR-VL-1.6`
- *et cetera*

# Deployment with Docker Compose

The [`gen_image_ui`](https://hub.docker.com/r/trevorwslee/gen-image-ui) web app is developed using Next.js with Python backend. Even though two components are involved -- a Next.js frontend and a Python backend with SQLite as storage -- the deployment of `gen_image_ui` is simplified with a single Docker image.

In the folder specific for `gen_image_ui` deployment, say `gen_image_ui_deployment`

* Create the subfolder `storage`. This subfolder will be used by the `gen_image_ui` deployment as storage for
  - configurations
  - databases
  - generated images


* Create the configuration subfolder `storage/config`

* In the configuration subfolder `storage/config`, create configuration file `.env` (i.e. `gen_image_ui_deployment/storage/config/.env`)
    <br>`.env` (like the [`.env.example`](https://github.com/trevorwslee/gen_image_ui_deployment_demo/blob/main/gen_image_ui_deployment/storage/config/.env.example) in the repository)
    ```
    WAVESPEED_API_KEY="<your wavespeed api key>"
    ```
  Notice:
  - You will specify configurations in `.env`, including your secret keys.
  - Above only has the Wave Speed AI API key, which you can get one from [Wave Speed AI](https://wavespeed.ai/). Basicallly, you need to sign up for an account then pre-pay for some credits for their services -- in the case of `gen_image_ui` -- for image generation as well as some LLM prompting for various purposes (like generate image prompt enhancement or giving short title to image prompts).
  - More API usages as well as other configurations will be mentioned later.

* In `gen_image_ui_deployment` folder, create the file `docker-compose.yml`, like
    <br>`docker-compose.yml` (like the [`docker-compose.yml`](https://github.com/trevorwslee/gen_image_ui_deployment_demo/blob/main/gen_image_ui_deployment/docker-compose.yml) in the repository)
    ```
    services:
      gen_image_ui:
          image: trevorwslee/gen-image-ui:0.4.1  # set the desired tag; e.g. 0.4.1, latest, dev
          user: "${UID}:${GID}"
          container_name: gen_image_ui
          ports:
            - "8080:3000"
          volumes:
            - ./storage:/app/backend/storage
          environment:
            - TZ=Asia/Hong_Kong
          restart: unless-stopped
    ```
  This is the Docker compose file for deployment of `gen_image_ui`. Notice
  - The Docker container name will be `gen_image_ui`.
  - The user is set to `${UID}:${GID}`, which ensures that the container runs with the same user and group IDs as the host system user.
  - The port mapping is `8080:3000`, which means you can access the `gen_image_ui` at `http://localhost:8080` in your browser. Rather than `8080`, you may have your preferred port for `gen_image_ui`.
  - The volume mapping is `./storage:/app/backend/storage`, which means that the `gen_image_ui` Docker container will use the subfolder `storage` for configurations and data storage, as hinted previously.
  - The environment variable `TZ` is set to `Asia/Hong_Kong` for setting the timezone. You can set it to one that matches your location. You may want to refer to [List of tz database time zones](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) for the value of `TZ`. 

To start the `gen_image_ui` web server (i.e. to bring up the `gen_image_ui` Docker container), in the folder `gen_image_ui_deployment`, run in a terminal
```
docker compose up -d
```

> If you want to, you can watch the logs of the `gen_image_ui` Docker container by running
> ```
> docker compose logs -f
> ```

Now that the `gen_image_ui` Docker container is up, you can access the `gen_image_ui` at `http://localhost:8080` with your browser. You should see the `gen_image_ui` home page like:

![](imgs/20260402142110.png)



# First Image Generation

Apparently, you can input the generate image prompt to the `Prompt` text box.

However, let's pretend that you don't yet have a good idea on what image to generate

You can click the `Sample Prompts` button <img src="imgs/btn_sample_prompts.svg" style="zoom:20%;"/> to see some sample prompts.

![](imgs/20260402150227.png)

After selecting the sample prompt, say the first one

![](imgs/20260402150527.png)

you click the `Generate Image` button <img src="imgs/20260402154842.png" style="zoom:20%;"/> to start the image generation.

![](imgs/20260402152851.png)

Notice that you are defaulted to use the AI model <img src="imgs/btn_ai.svg" style="zoom:20%;" /> `z-image/turbo -- 200/$`, which is the LLM model [`z-image/turbo` provided by Wave Speed AI](https://wavespeed.ai/docs/docs-api/wavespeed-ai/z-image-turbo), and [as recorded] the cost of image generation using the model is 200 images per 1 USD.


Let's try the second sample

![](imgs/20260402153225.png)

# Image Generation History

If you want to go back to previous image generation, you can click the `Gen Image History` button <img src="imgs/btn_prompt_history.svg" style="zoom:20%;"/> to see the history of image generations. 

![](imgs/20260402154105.png)

# Generate Image Prompt Enhancement

If you find that the image prompt feels too simple and boring, you can click the `Enhance Prompt` button <img src="imgs/btn_enhance_prompt.svg" style="zoom:20%;"/> to enhance the image generation prompt by the configured LLM model, so that the image generation prompt will become more detailed and interesting.


![](imgs/20260407162918.png)
Notice that I have specified some prompt enhancement hints:
* The enhanced prompt should produce a Cartoon style image
* The enhanced prompt should overlay some text on the image *automatically*

![](imgs/20260407163053.png)

After the prompt enhancement, if you find that the image prompt is not up to your taste, you can undo it and try again ... or you can edit the enhanced prompt directly yourself.

When you are ready to try the prompt out, simply click the `Generate Image` button <img src="imgs/20260402154842.png" style="zoom:20%;"/> ... wait and see the result


![](imgs/20260407163147.png)

At this point, if you find that the image is still missing something, like missing a good background, maybe you can try to "tell" the prompt enhancement LLM to add what is missing for you, like

![](imgs/20260407164718.png)

like add to the end of the prompt 
```
...
*** modification ***
- give the image a fun background that matches image
```
and then click the `Enhance Prompt` button <img src="imgs/btn_enhance_prompt.svg" style="zoom:20%;"/> again to further enhance the image prompt

![](imgs/20260407164742.png)


this time ... maybe skip all the hints ... see if the prompt enhancement LLM can help you to enhance the generate image prompt as you hope for

![](imgs/20260407164915.png)

The modified enhanced prompt is not exactly just adding a background to the original image ... but still ... fun to see the results of iterative prompt enhancements


# Use Another LLM Model for Image Generation

What about using a different LLM model for image generation, like a more expensive `nano-banana` model provided by Wave Speed AI?

You can select your choice of available AI models for image generation by clicking the `AI` list box <img src="imgs/btn_ai.svg" style="zoom:20%;" /> to select the desired AI model for image generation.

![](imgs/20260407170843.png)

![](imgs/20260407171133.png)

Wow!

Indeed, `gen_image_ui` supports some selected LLM models provided by Wave Speed AI
* from `z-image/turbo`
* to `nano-banana` / `nano-banana-2` / `nano-banana-pro`
* including LLM models that generate image in SVG format, like `recraft-20b-svg` / `recraft-v3-svg`

![](imgs/20260407181349.png)

Even though it is not obvious that the resulting image is very good, but considering that the image
<img src="imgs/img_recraft-20b-svg_16-9_f5450cbbaefc4047bf40bcd729855abc.svg" style="zoom:10%;"/>
is in SVG format, it is impressive afterall.


# Ideas for Image Generation

If you are trying to get some ideas on what image to generate, you can click the `Initialize Prompt` button <img src="imgs/btn_init_prompt.svg" style="zoom:20%;"/> to get some initial image generation prompt ideas, say, by getting "quote of the day" 

![](imgs/20260407214803.png)

![](imgs/20260407214829.png)

Before you click the `Generate Image` button, you may want to first enhance the prompt by clicking the `Enhance Prompt` button <img src="imgs/btn_enhance_prompt.svg" style="zoom:20%;"/> to see what differences it will make

![](imgs/20260407214925.png)

![](imgs/20260407215016.png)

Let's see the result image generation of the enhanced prompt

![](imgs/20260407215103.png)

Not very good. Maybe the model will work better without overlaying text.

Let's try `grok-imagine-image`

![](imgs/20260407215259.png)

Wow!

Just wonder what `nano-banana-pro` will give us!




Let's try something more abstract, like Chinese poems. Click the `Initialize Prompt` button <img src="imgs/btn_init_prompt.svg" style="zoom:20%;"/> and select "Chinese poem"

![](imgs/20260409094855.png)

Don't worry if you do not understand the Chinese poem, since even as Chinese myself, I do not understand many of the Chinese poems.

Nevertheless, let's enhance the prompt by clicking the `Enhance Prompt` button <img src="imgs/btn_enhance_prompt.svg" style="zoom:20%;"/> to see how LLM understands the Chinese poem


![](imgs/20260409095017.png)

Using the model `qwen-image` will produce result like

![](imgs/20260409095147.png)



# Initialize Prompt By Asking LLM Question

The `Initialize Prompt` button <img src="imgs/btn_init_prompt.svg" style="zoom:20%;"/> is also hooked up with LLM, and the LLM is configured with various tools, like "get weather info", of course in many cases, you will need to apply for API keys for the services

Assuming you have configured the API key for "get weather info" from [OpenWeather](https://home.openweathermap.org/users/sign_up) -- ***sign up*** for an `APP_ID` of their ***version 2.5*** APIs --
and put the API key to the configuration file `.env` like
```
OPEN_WEATHER_MAP_APP_ID="<your open weather map app id>"
DEFAULT_LOCATION_FOR_WEATHER_INFO="Hong Kong"
```
you then can simply put your question for LLM in the prompt text box

![](imgs/20260408105820.png)

then click the `Initialize Prompt` button <img src="imgs/btn_init_prompt.svg" style="zoom:20%;"/> to ask the question to LLM, and get the answer from LLM. 

![](imgs/20260408105907.png)

> The answer come back is in text form. This also means that you can get the answer elsewhere, and then put the answer text in the prompt text box yourself directly.

![](imgs/20260408110034.png)

Then, you can try to enhance what is in the prompt text area by clicking the `Enhance Prompt` button <img src="imgs/btn_enhance_prompt.svg" style="zoom:20%;"/>

![](imgs/20260408110155.png)


It is fun to see what the result of the enhanced prompt is

![](imgs/20260408110424.png)


Another very useful -- almost essential -- LLM tool is "web search" provided by [Tavily](https://www.tavily.com/)

Assuming you have put the API key for "web search" from [Tavily](https://www.tavily.com/) in the configuration file `.env` like
```
TAVILY_API_KEY="your tavily api key"
```

Then, you can ask LLM a question that possibly requires web search, like -- ```What is the highest mountain in the world?``` -- in the prompt text box

![](imgs/20260408172524.png)

![](imgs/20260408172551.png)

![](imgs/20260408172739.png)

Again, click the `Enhance Prompt` button <img src="imgs/btn_enhance_prompt.svg" style="zoom:20%;"/> to see what how LLM will turn that "answer text" into any image generation prompt

![](imgs/20260408172810.png)

![](imgs/20260408174231.png)

Not bad at all. Notice that the LLM model used for generation of the image is `flux-2-turbo -- 100/$` (`100/$` means 100 images per 1 USD), which is a more expensive model than `z-image/turbo` (`200/$`)

> [Tavily](https://www.tavily.com/) is not only used for LLM answering of questions, the "web search" service might also be used during LLM enhancing image generation prompts, in the discretion of the LLM model.


# Providing Reference Image

Since v0.3.1, selected AI models support providing a reference image to guide the image generation process.

Here is a sample image generation session with a reference image.

First, select a reference image by clicking the `Reference Image` box <img src="imgs/20260921105624.png" style="zoom:30%;"/> on the left side of the `Generate Image` button <img src="imgs/20260402154842.png" style="zoom:20%;"/>

Note that the `Reference Image` box will show the selected reference image, like <img src="imgs/20260921110415.png" style="zoom:40%;"/>. Clicking the selected reference image allows you to change the reference image (or remove it).


Next, enter to the `Prompt` text box, like

```
change all visible Chinese texts in the image to English
```

![](imgs/20260921111218.png)

and enhance the image generation prompt (notice that I will also try to make the overall style be cartoon-like)


![](imgs/20260921111255.png)


The prompt enhancement result will be like

![](imgs/20260921114142.png)


Select a better image generation AI model, like `gpt-image-2.5 🏞️ -- 41/$` (which is actually [*openai/gpt-image-2.5-sunburst/edit*](https://wavespeed.ai/docs/docs-api/openai/openai-gpt-image-2.5-sunburst-edit)) ... then generate image from the prompt  ... and see the result

![](imgs/20260921111850.png)

Let's compare the input and output images

| Input Image | Output Image |
|-------------|--------------|
| ![](imgs/ref_image_input.jpg) | ![](imgs/ref_image_output.jpg) |

***Note that with input reference image, the image generation will cost a bit more, but should not be much more expensive than without a reference image.***

For example, like in the above case:
- When a reference image is provided, the actual model will be [*openai/gpt-image-2.5-sunburst/edit*](https://wavespeed.ai/docs/docs-api/openai/openai-gpt-image-2.5-sunburst-edit), which will cost USD 0.039 per image generation, i.e. ~ 25/$
- Whereas if no reference image is provided, the actual model will be [*openai/gpt-image-2.5-sunburst/text-to-image*](https://wavespeed.ai/docs/docs-api/openai/openai-gpt-image-2.5-sunburst-text-to-image), which will cost USD 0.024 per image generation, i.e. ~ 41/$


Another simple use of reference image is ... simply ask LLM to redraw the input reference image using so specific style, like one you can select from the `Sample Prompts` button

First, select the reference image you want to redraw.
![](imgs/20261012124828.png)

Click the `Sample Prompts` button <img src="imgs/btn_sample_prompts.svg" style="zoom:20%;"/> to choose a sample prompt to "transform" the input reference image.

![](imgs/20261012124901.png)

... simply select the first one ... and see the "redrawn" result

![](imgs/20261012125008.png)

![](imgs/20261012125125.png)

Notice that the AI model used is `muse-image -- 90$`, and the input and redrawn images can be compared as:

| Input Image | Redrawn Image |
|-------------|--------------|
| ![](imgs/edit_image_input.png) | ![](imgs/edit_image_output.jpeg) |


# Upscaling Images

Since v0.3.2, making use of [Wavespeed AI LLM model](https://wavespeed.ai/models/wavespeed-ai/image-upscaler) to upscale images is supported.


To upscale an input image, simply select the `upscale-image-4k 🏞️ -- 100/$` AI model <img src="imgs/btn_ai.svg" style="zoom:20%;" />, then select the input image by clicking the `Reference Image` box <img src="imgs/20260921105624.png" style="zoom:30%;"/>, like

![](imgs/20260927215549.png)

Clicking the `Generate Image` <img src="imgs/20260402154842.png" style="zoom:20%;"/> button will upscale the input image to 4K resolution, rather than generating a new image from scratch. The cost will be 100 images per $1 USD.

Notice that you have a choice of upscaled image output format -- `png`, `jpeg`, or `webp`.

| `PNG` Input Image | `JPEG` Output Image |
|-------------------|---------------------|
| ![](imgs/upscale_input.png) | ![](imgs/upscale_output.jpeg) |


# Using Midjourney / Stable Diffusion  for Image Generation

It is possible to use Midjourney / Stable Diffusion for image generation with `gen_image_ui` as well.
- For Midjourney, the supported service provider is [TTAPI](https://www.ttapi.com/)
- For Stable Diffusion, the supported service provider is [platform.stability.ai](https://platform.stability.ai/)

If you want to use Midjourney / Stable Diffusion for image generation, you will need to get API keys for the services, and put the API keys in the configuration file `.env` like
```
STABILITY_API_KEY="..."
TT_API_KEY="..."
```
![](imgs/20260408183716.png)

![](imgs/20260408183812.png)

# Category Selection

Each generated image can have a custom category assigned to it.

> One side-effect of assigning a category to a generated image is, like marking it as "favorite", it will not be cleaned up.

If you don't yet have custom category to assign to a generated image, you can create one like:

![](imgs/20260804230000.png)

select `(add 🏷️)`

in the dialog popped up, enter the new category

![](imgs/20260804230352.png)

see that the generated image is assigned to the new category

![](imgs/20260804233013.png)

If you now select another generated image from the `Gen Image History`, you can assign it the created category, like:

![](imgs/20260804230710.png)

![](imgs/20260804230722.png)

Now that generated images are assigned to respective categories, you can filter them out in `Gen Image History`, like:

![](imgs/20260804231017.png)

The `Add Category` dialog also allows you to rename / delete a category -- a pre-selected category -- like:

![](imgs/20260804231245.png)

select `(add / edit 🏷️)`

![](imgs/20260804231344.png)

|  |  |
|--|--|
|![](imgs/20260804231416.png)|![](imgs/20260804231448.png)|

> * If you rename a category, ***all*** generated images assigned to the category will be renamed to the new category name. (If the new category name is the same as an existing category, then the generated images will be assigned to the existing category.)
> * If you delete a category, ***all*** generated images assigned to the category will be unassigned from the deleted category.


# `Gen Image History` Layout

The `Gen Image History` provides different layout options for picking history record from the generated images. You can select the layout like by clicking the <img src="imgs/btn_gen_img_history_layout.svg" style="zoom:20%;" /> button like

![](imgs/20260804234225.png)

There are four `Gen Image History` layout options

|  |  |  |  |
|--|--|--|--|
|![](imgs/20260804234225.png)|![](imgs/20260804234254.png)|![](imgs/20260804234315.png)|![](imgs/20260804234338.png)|


# Feature Enabler -- LLM Chat Completions

The app `gen_image_ui` uses LLM "chat completions" for various purposes, like image generation prompt enhancements, as well as giving short titles to image generation prompts, etc.

If you prefer to, you can use the LLM provided by [OpenRouter](https://openrouter.ai/). Simply put the OpenRouter API key in the configuration file `.env` like
```
OPENROUTER_API_KEY="<your openrouter api key>"
```
When OpenRouter API key is configured, the default LLM provider for "chat completions" will be OpenRouter.

Or, you can use [Requesty](https://www.requesty.ai/) as the LLM provider for "chat completions". Simply put the Requesty API key in the configuration file `.env` like
```
REQUESTY_API_KEY="<your requesty api key>"
```

In case you want to  explicitly specify which LLM model as the default model, you can do so by setting it in the `.env` file; you can specify the LLM model to use for "chat completions" in `.env` like
```
OPENAI_MODEL="qwen/qwen3-30b-a3b-instruct-2507"
```
This configuration applies to using Wave Speed AI's LLM models / OpenRouter LLM models / Requesty LLM models for "chat completions".

> Note: in case you provided api keys for multiple LLM providers, e.g. both OpenRouter and Requesty, the provider to use for the default model can be specified like 
> ```
> OPENAI_ROUTER = "requesty"  # or "openrouter" or "wavespeed" or "openai"
> ``` 

Yes, you can choose to use OpenAI's "chat completions" directly. Simply configure the OpenAI API key in `.env` like
```
OPENAI_API_KEY="<your openai api key>"
OPENAI_MODEL="gpt-4o"
```
(Since I live in Hong Kong, I don't have the luxury to use OpenAI's API, so I have not tried it out. But I believe it should work just fine.)

You may also want to try out local deployment of LLM models like `gemma-4-e4b-it`. The following highlights such setup with [LM Studio](https://lmstudio.ai/)

1) Setup LM Studio, starting the Local Server

   ![](imgs/20260409124504.png)

   Notice:
   - The port is `8877`; you can set your preferred port
   - "Serve on Local Network" is enabled; you will need this since to `gen_image_ui`, `localhost` is the container environment that runs it,
    while the LM Studio Local Server is running somewhere in your local network
   - See that the LM Studio Local Server is "reachable at" `http://192.168.0.127:8877`; yours IP address certainly will be different

2) Add to the `gen_image_ui` configuration file `.env`
   ```
   OPENAI_API_KEY="lmstudio"
   OPENAI_BASE_URL="http://192.168.0.127:8877/v1"
   OPENAI_MODEL="gemma-4-e4b-it"
   ```
   Notice:
   - even accessing your LM Studio Local Server does not require key, you still have to set `OPENAI_API_KEY` to something
   - `OPENAI_BASE_URL` specifies IP and port that match that of your LM Studio Local Server


# UI for LLM Chat

Since version 0.2.1, a new UI tab for simple LLM chat has been added to `gen_image_ui`. You can select the "LLM Q&A" tab to access the UI for LLM chat.

> For the LLM chat responses to be more "updated" and "accurate", it is strongly suggested that the above-mentioned "web search" with [Tavily](https://www.tavily.com/) be configured.


The features of LLM chat in `gen_image_ui` includes:
- If LLM model supports, can associate an input image with the chat session, allowing the LLM to reference the image in its responses.
- Persistance of chat session history
  * with short title given to the chat session (by LLM) 
  * can be can be categorized / marked as "favorite" for keeping the history without being cleaned up
- Undo / redo of chat messages (even if carried on from chat history)
- *et cetera*


![](imgs/20260528152810.png)

Here is a sample chat I started with the question: `which is the most famous painting in the world?` 

![](imgs/20260528154248.png)

If click the <img src="imgs/btn_forward_answer.svg" style="zoom:20%;" /> / <img src="imgs/btn_forward_answer_old.svg" style="zoom:20%;" /> button below the LLM response message, the simplier version of the LLM response message will be transferred as the "gen image" prompt, so that it is ready to be used for image generation, or for further prompt enhancement, etc.

![](imgs/20260528154436.png)

![](imgs/20260528154501.png)

You are able to mark a LLM chat session history as "favorite", which you can bring back with the `Chat History` button <img src="imgs/btn_llm_chat_history.svg" style="zoom:20%;" />. If you want to, you can continue with any one of the LLM chat sessions you selected from the history.

![](imgs/20260528155939.png)

As mentioned previously, setting up [Tavily](https://www.tavily.com/) web search is strongly recommended for more "updated" and "accurate" LLM chat responses. Here is a  LLM chat question:
```
Which is the latest and most powerful LLM model provided by OpenAI?
```

And the LLM response can be like:
![](imgs/20260914132826.png)


Other than tool that enable web search with service provided by Tavily, tool to search for images / photos via [PixaBay](https://pixabay.com/) is also available.


Assuming you have an API key for API service from [PixaBay](https://pixabay.com/),  in the configuration file `.env`, setup the API key like
```
PIXABAY_API_KEY="your pixabay api key"
```

With such image / photo search setup, you can ask LLM question like:
```
Find me one or two beautiful background photos for the phrase "White dew cools the green at break of day"
```

And the LLM response can be like:
![](imgs/20260914134743.png)

![](imgs/20260914134826.png)


# LLM Model Selection

You can make some special configurations such that alternative LLM models (other than the default ones) can be selected and tried out, for
- image generation prompt enhancement
- LLM chat 

For example, add to `.env`
```
GEN_IMAGE_ENHANCE_PROMPT_ALTERNATIVE_LLM_SPECS="
    qwen3-235b::qwen/qwen3-235b-a22b-2507@wavespeed,
"
LLM_CHAT_ALTERNATIVE_LLM_SPECS="
    deepseek-v4-pro::deepseek/deepseek-v4-pro^0.2@wavespeed,
    kimi-k2.6::moonshotai/kimi-k2.6<I>@openrouter,
    gpt-4o-mini::gpt-4o-mini@eu<I>@requesty,
    local-gemma::gemma-4-e4b-it@http://192.168.0.17:8877/v1[lmstudio],
    local-qwen3::qwen3-vl-2b-instruct<I>@http://192.168.0.127:8877/v1[lmstudio]
"
```
- `GEN_IMAGE_ENHANCE_PROMPT_ALTERNATIVE_LLM_SPECS` and `LLM_CHAT_ALTERNATIVE_LLM_SPECS` specify, on top of the defaults, the alternative LLM models for image generation prompt enhancement and LLM chat respectively.
- The format of each LLM model specification is `<name>::<model>^<temperature>@<base_url>[<api_key>]`, where
  - `<name>` is the name of the LLM model, which will be shown in the UI for selection
  - `<model>` is the model identifier, which is used to specify the LLM model to use for the API calls
  - `<temperature>` is the temperature of the API calls, which is used to control the randomness of the model's output; ***if omitted, no temperature will be passed to the API calls***
  - `<base_url>` is the base URL of the LLM model provider, which is used to as the endpoint for the API calls; some special values of `<base_url>` are
     - `openrouter` for OpenRouter
     - `wavespeed` for Wave Speed AI
     - `openai` for OpenAI
  - `<api_key>` is the API key for the LLM model provider, which is used to authenticate the API calls;
    ***note that when the `<base_url>` is `wavespeed` / `openrouter`, the API key can be deduced from other configuration like `WAVESPEED_API_KEY` / `OPENROUTER_API_KEY` in `.env`; in such case, `<api_key>` can be omitted***
  - If the model supports input reference image, you can indicate it by appending `<I>` to the model specification (`<model>^<temperature>`).

![](imgs/20260701230617.png)

![](imgs/20260701230710.png)

# UI for Paddle OCR (Local Deployment)

Since version 0.4.0, the `gen_image_ui` app includes a simple UI for locally deployed Paddle OCR, more precisely, [PaddleOCR-VL-1.6](https://www.paddleocr.ai/main/en/quick_start.html).

When setup and configured (more on the setup later), one can go to the OCR tab

![](imgs/20261010001433.png)

Select the image to OCR and click the `Perform OCR` button

![](imgs/20261010001128.png)

After a while -- may be a long while if your local deployment of Paddle OCR is slow -- OCR result should show up as below

![](imgs/20261010001338.png)


Not only that you can see the `markdown` OCR result, you can download the `markdown` result as `PDF` as well. Just click the `Download` button <img src="imgs/btn_download.svg" style="zoom:20%;"/> to download the [OCR result PDF file](imgs/Paddle-OCR-result-ocr_01.pdf)

Note that the image to OCR is actually "borrowed" from the [`PaddleOCR-VL` demo Hugging Face site](https://huggingface.co/spaces/PaddlePaddle/PaddleOCR-VL_Online_Demo)

The OCR support assumes a local deployment of Paddle OCR -- `PaddleOCR-VL-1.6` -- with `llama.cpp`

Therefor, indeed, you will ***need to first install*** the v0.6.0 of `llama.cpp`server -- [`llama.cpp` GitHub](https://github.com/ggml-org/llama.cpp)

> [Version 0.6.0](https://github.com/ggml-org/llama.cpp/releases/tag/v0.6.0) -- the latest release as of this writing -- is the version of `llama.cpp` that I have tested.

![](imgs/20261010203938.png)


Go to the [Nightly build: `b11429`](https://github.com/ggml-org/llama.cpp/releases/tag/b11429) page


![](imgs/20261010204331.png)

Download the ZIP file approproate for you -- for me, `Windows x64 (CPU)`

![](imgs/20261010204650.png)


Extract the files in the downloaded ZIP file to a permanent folder -- e.g., `C:\tools\llama_cpp` -- which should be all files need to run `llama.cpp` server (`llama-server`)

![](imgs/20261010205306.png)

Since you will be entering command to the terminal in order to run `llama-server`, it is ***important*** to have the directory containing `llama-server` executable -- i.e. `C:\tools\llama_cpp` -- in your system `PATH`.

Try to make sure `llama-server` is installed correctly

run in a terminal
```
llama-server --version
```

and you should see something like
```
version: 0.6.0-dev (build 11429, commit d81235049)
built with Clang 20.1.8 for Windows x86_64
```

Now, try to run `llama-server` as a server (that hosts no models), like
```
llama-server --port 18080
```

you should see something like
```
0.00.003.131 I srv  llama_server: initializing ...
0.00.032.503 I cmn  common_param: common_params_print_info: verbosity = 3 (adjust with the `-lv N` CLI arg)
0.00.037.079 I srv    operator(): Available models (0):
0.00.037.088 I srv    operator():   no models found on the system (visit https://llama.app/models for suggestions)
0.00.037.171 W srv  llama_server: security: no API key is set and CORS allows all origins (see https://github.com/ggml-org/llama.cpp/pull/25655)
0.00.037.182 W srv  llama_server: security: router mode enabled - do not expose to untrusted environments
0.00.037.185 I srv  llama_server: starting server in router mode. models will be automatically loaded on-demand
0.00.042.327 I srv  llama_server: listening on http://127.0.0.1:18080
```

Now, use your browser to visit the page `http://127.0.0.1:18080/v1/models`

you should see a JSON response, like:
```
{
  "data": [],
  "object": "list"
}
```

This proves that your installation of `llama-server` is working correctly, and is ready to host models.

For `PaddleOCR-VL-1.6` running with `llama-server`, you will need to download model files from [Hugging Face](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.6-GGUF/tree/main)
* `PaddleOCR-VL-1.6-GGUF.gguf`
* `PaddleOCR-VL-1.6-GGUF-mmproj.gguf`

![](imgs/20261010211222.png)

Save the two files in some directory, e.g. `C:\AI\paddleocr\`, you should end up having the files:
* `C:\AI\paddleocr\PaddleOCR-VL-1.6-GGUF.gguf`
* `C:\AI\paddleocr\PaddleOCR-VL-1.6-GGUF-mmproj.gguf`


Now, you are ready to run `llama-server` and have it host the `PaddleOCR-VL-1.6` model. You can start the server with the following command [for PowerShell]:
```
llama-server `
    -m C:\AI\paddleocr\PaddleOCR-VL-1.6-GGUF.gguf `
    --mmproj C:\AI\paddleocr\PaddleOCR-VL-1.6-GGUF-mmproj.gguf `
    --port 18080 `
    --host 0.0.0.0 `
    --temp 0
```

when you see
```
...
0.09.269.288 I srv  llama_server: model loaded
0.09.269.490 I srv  llama_server: listening on http://0.0.0.0:18080
```

you can use your browser to visit the page `http://127.0.0.1:18080/v1/models` again ... the JSON response should be more "complex", listing the models the `llama-server` is currently hosting

Apparently, the `gen-image-ui` app which runs inside a Docker container will not be able to access the `llama-server` with IP `127.0.01`, since the container has it's own "localhost". Hence, you need to use the host machine's IP address to access the `llama-server` > from within the container, say, `192.168.0.127` (your host machine's IP address may be different).

Sometimes, using `localhost` / `127.0.0.1` works, but fails when using the host machine's IP address, due to various issues like firewall issue. So, try again with `http://192.168.0.127:18080/v1/models` to make sure the `llama-server` is accessible using the host machine's IP address.

Anyway, this is how you run the local `PaddleOCR-VL-1.6` deployment with `llama-server`, as expected by `gen-image-ui`.

To configure `gen-image-ui` to use the local `PaddleOCR-VL-1.6` deployment for the OCR functionality, add to the `.env` configuration file like:
```
PADDLE_OCR_SERVER_URL="http://192.168.0.127:18080/v1"
```

That is it. After restarting the `gen-image-ui` Docker container, you should have the `OCR` tab as a simple UI for making use of PaddleOCR-VL-1.6 to perform OCR tasks.


To ensure your `llama-server` is deployed as a server -- i.e. can be automatically restarted with your machine reboots -- [PM2](https://pm2.keymetrics.io/) can be used.
Here, I will provide some highlights for what needs be done in Windows environment.
* Install `pm2` globally using `npm`:
  ```
  npm install pm2@latest -g
  ```
* Install and initialize the startup package globally, this package is needed for "automatically starting `pm2` processes on system boot":
  ```
  npm install pm2-windows-startup -g
  ```
  Then, initialize it
  ```
  pm2-startup install
  ```   
  
From now on, whatever [saved] task list `pm2` is managing will be automatically restarted on system boot. 

For example, the above mentioned task can be started and added to `pm2` task list in PowerShell like:
```
pm2 start llama-server --name "paddle-ocr-server" '--' `
    -m /AI/paddleocr/PaddleOCR-VL-1.6-GGUF.gguf `
    --mmproj /AI/paddleocr/PaddleOCR-VL-1.6-GGUF-mmproj.gguf `
    --port 18080 --host 0.0.0.0 --temp 0
```
> notice the '--' to separate the `pm2` options from the actual command options.

Whenever the task list changed, you save the task list like
```
pm2 save
```

you can use ```pm2 monit``` to check the stats managed by `pm2`

![](imgs/20261016145448.png)


+
# Setting up Users

The app `gen_image_ui` supports multiple users, with each user having his / her own private storage allotment for his / her generated image outputs and preferences.

In the simplest case, you can simply setup "login users" (***with no actual login authentication needed***) in the configuration file `.env` like
```
LOGIN_ALLOWED_EMAILS="peterpan@gmail.com,wendydarling@gmail.com,tinkerbell@gmail.com"
```
Since ***no actual login authentication is needed***, anyone can "login" the `gen_image_ui` web UI deployment; nevertheless, one gets to choose who he / she is -- and is expected to be honest about it -- so that the generated image outputs will be stored in the correct user's private storage allotment.

![](imgs/20260624172701.png)

![](imgs/20260624174602.png)


A *more secure* way is to setup for each login user a specific link to the app deployment (which can be hard to guess without it having given to the right person) like:
```
LOGIN_ALLOWED_EMAILS="
  b38447f2-3d35-45ca-972a-e1578a57c545::peterpan@gmail.com,
  9d1640e1-365a-48ce-8172-fb938ee1f04f::wendydarling@gmail.com,
  3c708767-413e-45c6-aa72-eb4be54eb8f0::tinkerbell@gmail.com
"
```

With such a *more secure* setup, the normal link to the `gen_image_ui` deployment will not work

![](imgs/20260624175546.png)

However, based on the above configuration, the link for `peterpan@gmail` will be -- `http://192.168.0.127:8080/users/b38447f2-3d35-45ca-972a-e1578a57c545`

![](imgs/20260624175504.png)

Notice that the pattern of the link is `<host>:<port>/users/<user-id>`, where `<user-id>` is the identifier (better be UUID) specified in the configuration file `.env` for the user, in this case, `b38447f2-3d35-45ca-972a-e1578a57c545` for `peterpan@gmail.com` -- `b38447f2-3d35-45ca-972a-e1578a57c545::peterpan@gmail.com`

The ultimate secure way to login `gen_image_ui` is to setup Google OAuth2 single sign-on (SSO) for the app. I will not be showing the details here, since it is a bit more involving to do such Google OAuth2 single sign-on (SSO) setup.

# "Owner" User

It can be specified that a specific user is the "owner" of the `gen_image_ui` app deployment, like
```
OWNER_EMAIL="peterpan@gmail.com"
```

Currently, in most cases, the "owner" is not special.

***Nevertheless, any outputs of the "default user" (the "user" when no `LOGIN_ALLOWED_EMAILS` is setup) will be transferred to the "owner" user, when the app starts up.***




# Enjoy!

Have fun with `gen_image_ui`!

> Peace be with you!
> May God bless you!
> Jesus loves you!
> Amazing Grace!


p.s. Should you be interested in trying out a demo deployment first, you can visit my personal demo site -- https://demo-gen-image-ui.trevorwslee.duckdns.org/




