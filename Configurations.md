# Method of configuration
Unibot currently supports two methods to provide configurations (API credentials, tokens, etc.):
1. Through environmental variables (`.env`)
2. Through `settings.py`
## Method 1: Through environmental variables (`.env`)
* Step 1: At the root folder (main folder of Unibot, where `bot.py` is stored), create a `.env` file
> It is **important** that the file name is `.env` and **strictly** `.env`, because that is what Unibot will check for configurations in.

> Just as how it is **important** that the file name is `.env`, it **must begin with a dot**.
❌ `env`
✅ `.env`

* Step 2: Fill in the values using the format below:
```env
TOKEN=
# API credentials
CHATBOT_BRAIN_ID=
CHATBOT_API_KEY=
WEATHER_API_KEY=
# Endpoints
WEATHER_API_ENDPOINT=
CHATBOT_API_ENDPOINT=
TRIVIA_API_ENDPOINT=
FACTS_API_ENDPOINT=
JOKES_API_ENDPOINT=
CATS_API_ENDPOINT=
DOGS_API_ENDPOINT=
FOXES_API_ENDPOINT=
DICTIONARY_API_ENDPOINT=
# Google Search Engine Details
GOOGLE_SEARCH_CX=
GOOGLE_SEARCH_API_KEY=
```
We will explain in further detail later in this page what each key is and what value it needs.
> The comments (i.e. the lines that start with `#`) are comments and not configuration keys, they are there for cosmetic and separation purposes.

* Step 3: Congratulations!

You have filled in the required configuration keys, and now you can start Unibot as usual!

## Method 2: Through `settings.py`
* Step 1: At the root folder (main folder of Unibot, where `bot.py` is stored), create a `settings.py` file
> It is **important** that the file name is `settings.py` and **strictly** `.env`, because that is what Unibot will check for configurations in.


* Step 2: Fill in the values using the format below:
```py
TOKEN = ""
# API credentials
CHATBOT_BRAIN_ID = ""
CHATBOT_API_KEY = ""
# Endpoints
CHATBOT_API_ENDPOINT = ""
TRIVIA_API_ENDPOINT = ""
FACTS_API_ENDPOINT = ""
JOKES_API_ENDPOINT = ""
CATS_API_ENDPOINT = ""
DOGS_API_ENDPOINT = ""
FOXES_API_ENDPOINT = ""
DICTIONARY_API_ENDPOINT = ""
# Google Search Engine Details
GOOGLE_SEARCH_CX = ""
GOOGLE_SEARCH_API_KEY = ""
```
We will explain in further detail later in this page what each key is and what value it needs.
> The comments (i.e. the lines that start with `#`) are comments and not configuration keys, they are there for cosmetic and separation purposes.

* Step 3: Congratulations!

You have filled in the required configuration keys, and now you can start Unibot as usual!

# Filling configuration keys
Now, you've made your configuration file and copied the format, but how would you fill the configuration keys?

That depends on what method of configuration you're using.
## Through environmental variables (`.env`)
No need for `""` or `''` marks, just place the value after the `=` sign.
**Example**:
```env
TOKEN=XXXXYYYYZZZZ
```

## Through `settings.py`
You've got to place the value between the provided `""` mark.
**Example**:
```py
TOKEN = "XXXXYYYYZZZZ"
```
> If you'd like, you can replace the `""` mark with `''`, for example:
> ```py
> TOKEN = 'XXXXYYYYZZZ'
> ```

# Choosing a method
You can choose either method for configuration, both will provide the same value.

**HOWEVER:** please choose *one* configuration method, and not both.

By default, Unibot resorts to finding a required configuration key in `settings.py`, and if it couldn't find it, it resorts to environmental variables (`.env`).

# Explanation of configuration keys
## Main configuration keys
These are the most **important** configuration keys.
| Configuration key    | Explanation           |
| :------------------: | :-------------------: |
| `TOKEN`              | This is the Discord bot token. This is what powers Unibot through the Discord API. |

## Chatbot configuration keys
These are all keys relating to credentials for the chat-bot feature/command (`$$chatbot`).
| Configuration key    | Explanation           |
| :------------------: | :-------------------: |
| `CHATBOT_BRAIN_ID`   | The brain ID of the chat-bot. The brain is the main aspect of the chat-bot and the one that powers it. |
| `CHATBOT_API_KEY`    | The key of the chat-bot API. This is what authorizes a request to the chat-bot API. |
| `CHATBOT_API_ENDPOINT` | The chat-bot API URL/endpoint that Unibot will send a request to. |

## CGE/GIS configuration keys
There are all keys relating to credentials for the image searching feature/command (`$$image`).

The image searching feature/command (`$$image`) is powered by the CSE (Custom Search Engine) API, more specifically the GIS (Google Image Search) function, all provided by Google.

## Miscellaneous configuration keys
These are all keys powering certain commands or aspects of Unibot.