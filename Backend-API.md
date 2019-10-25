This page describes the API of the backend.

The backend is a "serverless" REST API deployed to AWS Lambda with [Zappa](https://www.zappa.io/) and distributed via [Cloudfront](https://aws.amazon.com/cloudfront/). You can find the endpoint [here](https://dv2dt9p1r9xgg.cloudfront.net/).

BibleFeed is a classic [JAM-stack](https://jamstack.org/) project. The website delivered to the end user via static file hosting does not contain content (like feeds, titles or translations) but calls the backend API to fetch it directly to the user's device.

The following section describes the API so that every developer has an overview about which routes are available and what data they return.

# Routes

### `/`
#### Description:
Default route which should not be called by the client. For information purposes only.
#### Parameters: _None_
#### Example call: https://dv2dt9p1r9xgg.cloudfront.net/
#### Response:
```json
"Faithbook API"
```

### `/init`
#### Description:
Returns the app's full content based on the user's browser's preferred language. Usually the first call a new client should make to the backend during initialisation. 
#### Parameters: _None_
#### Example call: https://dv2dt9p1r9xgg.cloudfront.net/init
#### Response:
```
{
   "language": "en",
   "translations": [
      {
         "abbreviation": "ESV",
         "nativeName": "English Standard Version"
      },
      {
         "abbreviation": "KJV",
         "nativeName": "King James Version"
      },
      ...
   ],
   "titles": [
      {
         "key": "daily",
         "title": "Daily Feed",
      },
      {
         "key": "friendship",
         "title": "Friendship",
      },
      ...
   ],
   "feed": {
      "id": "daily",
      "posts": [
         {
            "id": 0,
            "post_text": "",
            "post_source": "",
            "category": "",
            "image_url": "",
            "author_name": "",
            "author_hotlink": "",
            "author_image_url": "",
            "alt_text": "",
         },
         {
            "id": 0,
            "post_text": "",
            "post_source": "",
            "category": "",
            "image_url": "",
            "author_name": "",
            "author_hotlink": "",
            "author_image_url": "",
            "alt_text": "",
         },
         ...
      ]
   }
}
```

### `/initLanguage`
#### Description:
Returns translations, titles and standard ("daily") feed for a language. Usually called when language was changed by user.
#### Parameters:
- language _string_ (must be [ISO-639-1 code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes))
#### Example call: https://dv2dt9p1r9xgg.cloudfront.net/translationsAndTitles?language=en
#### Response:
```
{
   "translations": [
      {
         "abbreviation": "ESV",
         "nativeName": "English Standard Version"
      },
      {
         "abbreviation": "KJV",
         "nativeName": "King James Version"
      },
      ...
   ],
   "titles": [
      {
         "key": "daily",
         "title": "Daily Feed",
      },
      {
         "key": "friendship",
         "title": "Friendship",
      },
      ...
   ],
   "feed": {
      "id": "daily",
      "posts": [
         {
            "id": 0,
            "post_text": "",
            "post_source": "",
            "category": "",
            "image_url": "",
            "author_name": "",
            "author_hotlink": "",
            "author_image_url": "",
            "alt_text": "",
         },
         {
            "id": 0,
            "post_text": "",
            "post_source": "",
            "category": "",
            "image_url": "",
            "author_name": "",
            "author_hotlink": "",
            "author_image_url": "",
            "alt_text": "",
         },
         ...
      ]
   }
}
```

### `/feed`
#### Description:
Returns the feed for a specific category in a specific translation.
#### Parameters:
- category _string_
- translation _string_ (must be `abbreviation` field of a translation sent by the backend)
#### Example call: https://dv2dt9p1r9xgg.cloudfront.net/feed?category=friendship&translation=ESV
#### Response:
```
{
   "id": "friendship",
   "posts": [
      {
         "id": 0,
         "post_text": "",
         "post_source": "",
         "category": "",
         "image_url": "",
         "author_name": "",
         "author_hotlink": "",
         "author_image_url": "",
         "alt_text": "",
      },
      {
         "id": 0,
         "post_text": "",
         "post_source": "",
         "category": "",
         "image_url": "",
         "author_name": "",
         "author_hotlink": "",
         "author_image_url": "",
         "alt_text": "",
      },
      ...
   ]
}
```
### `/translations`
_(Will be deprecated soon. Use `/translationsAndTitles` instead.)_
#### Description:
Returns the translations available for a specific language.
#### Parameters:
- language _string_ (must be [ISO-639-1 code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes))
#### Example call: https://dv2dt9p1r9xgg.cloudfront.net/translations?language=en
#### Response:
```
[
   {
      "abbreviation": "ESV",
      "nativeName": "English Standard Version"
   },
   {
      "abbreviation": "KJV",
      "nativeName": "King James Version"
   },
   ...
]
```

### `/allCategories`
_(Will be deprecated soon. Use `/translationsAndTitles` instead.)_
#### Description:
Returns the titles available for a specific language.
#### Parameters:
- language _string_ (must be [ISO-639-1 code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes))
#### Example call: https://dv2dt9p1r9xgg.cloudfront.net/allCategories?language=en
#### Response:
```
[
   {
      "key": "daily",
      "title": "Daily Feed",
   },
   {
      "key": "friendship",
      "title": "Friendship",
   },
   ...
]
```