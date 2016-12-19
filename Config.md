# Config

The PHPSaasWrapper has been built to store the api information in the `config.php` in the `EONConsulting\PHPSaasWrapper\src\Factories` namespace.

All the API's you wish to harness will need to go into the `$data` array. The structure is as follows:

````
'oauth' => [
    'return_uri' => 'http://project_url.dev/_eon_phpsaaswrapper/auth/callback',
    'allows' => [
        'api_name_1' => [
            'requires' => [
                'client_id',
                'redirect_uri'
            ],
            'client_id' => '123abc',
            'secret' => 'abc123',
            'requires_auth' => 'true',
            'redirect_uri' => 'https://example.com/login/oauth/authorize',
            'redirect_uri_skeleton' => 'https://example.com/login/oauth/authorize?client_id=--client_id--&redirect_uri=--redirect_uri--',
            'access_token_uri' => 'https://example.com/login/oauth/access_token',
        ],
        'api_name_2' => [
            'requires' => [
                'user_key',
                'output'
            ],
            'user_key' => '123',
            'client_id' => '123',
            'secret' => '',
            'requires_auth' => 'false',
            'redirect_uri' => '',
            'redirect_uri_skeleton' => '',
            'access_token_uri' => '',
            'output' => 'json',
            'api_uses' => [
                'endpoint_group_1' => [
                    'endpoint_1_key',
                    'endpoint_2_key',
                    'endpoint_3_key',
                ],
                'endpoint_group_2' => [
                    'endpoint_4_key',
                    'endpoint_5_key',
                    'endpoint_6_key'
                ],
                'endpoint_group_3' => [
                    'endpoint_7_key'
                ]
            ],
            'api_links' => [
                'endpoint_1_key' => 'http://example.com/example?key=--user_key--&output=--output--',
                'endpoint_2_key' => 'http://example.com/example?key=--user_key--&output=--output--',
                'endpoint_3_key' => 'http://example.com/example?key=--user_key--&output=--output--',
                'endpoint_4_key' => 'http://example.com/example?key=--user_key--&output=--output--',
                'endpoint_5_key' => 'http://example.com/example?key=--user_key--&output=--output--',
                'endpoint_6_key' => [
                    'uri' => 'http://example.com/example?key=--user_key--&recipe=--recipe--&output=--output--',
                    'requires' => [
                        'user_key',
                        'recipe',
                        'output'
                    ]
                ],
                'endpoint_7_key' => 'http://example.com/example?key=--user_key--&output=--output--',
            ],
            'templates' => [
                'endpoint_1_key' => '_endpoint_1_key_template_name',
                'endpoint_2_key' => '_endpoint_2_key_template_name',
                'endpoint_3_key' => '_endpoint_3_key_template_name'
            ]
        ],
        'api_name_3' => [
            ...
````

Now let's give a real example to explain what is going on here.

We are going to implement 2 API's with different ways of exposing endpoints.
The first API we are going to consume is [Harvards' CS50 API](https://cs50.3scale.net/) and then the second is [UBC Library's Open Collection API](https://open.library.ubc.ca/docs). 

The first API is pretty simple, simple endpoints, simple use.
The second API is more complex, having multiple endpoints for each item. We will go through what I mean by this later.

## Setup an API config

Let's have a look at how to setup an API config.

The general rule of thumb with the `PHPSaaSWrapper` is that it goes `'oauth.allows.<insert api name here>'`. That `api name` is a key. It needs to be a slug. It is also just for reference, so it does not need to be official by the API themselves, this just is so we know when to use which API.

Generally I try to put the default needed data at the top of the array and the content that changes towards the bottom. 

### requires

````
'api_name_1' => [
    'requires' => [
        'client_id',
        'redirect_uri'
    ],
````

The `requires` key that goes in the root of the api is a default / fallback for all the api links / uri's. If most URL's require the `client_id` and `redirect_uri` to be passed through, stick it in here to avoid putting a `requires` array on all of the endpoints. You can have any keys go in here, no problem.

Anything that is in the `requires` array, be it in the root or the actual endpoint, will need to be in the root of the api, ie:

````
'api_name_1' => [
    'client_id' => '123',
    'redirect_uri' => 'http://...'
````

### user_key && client_id

````
'user_key' => '123',
'client_id' => '123',       
````

Due to different API's calling they main key different names (API key, user key, client key, etc.) We have used client_id for ours. But you can use any of those you like. Just make sure that you put in the key into the `client_id` field. 

### Authentication

````
'secret' => '',
'requires_auth' => 'false',
'redirect_uri' => '',
'redirect_uri_skeleton' => '',
'access_token_uri' => '',
````

The PHPSaaSWrapper is build to use OAuth on API's that require authentication other than passing a key.

If the API requires authentication, set the `requires_auth` to `true`, otherwise set it to `false`.

then we have a `redirect_uri`, `redirect_uri_skeleton` and `access_token_uri`.

The `redirect_uri` and `redirect_uri_skeleton` are the same endpoint, except the skeleton has the `GET` parameters that it will require.

It will make a request to the `redirect_uri` and if it validates, then it will make a request to receive an access token from the `access_token_uri`.

### API Uses

Simple use

````
'api_uses' => [
    'endpoint_group_1' => [
        'endpoint_1_key',
        'endpoint_2_key',
        'endpoint_3_key',
    ],
    'endpoint_group_2' => [
        'endpoint_4_key',
        'endpoint_5_key',
        'endpoint_6_key'
    ],
    'endpoint_group_3' => [
        'endpoint_7_key'
    ]
],
````

Complex use

````
'api_uses' => [
      'endpoint_1_key' => ['id' => 'endpoint_id', 'label' => 'Title for label', 'use' => 'id'],
      'endpoint_2_key' => ['id' => 'endpoint_id', 'label' => 'Title for label', 'use' => 'id'],
],
````

We now come to specifying the uses of the API. These can be straight endpoints specified, or they can be wrapped in groups. This will just be the key for the actual link, it won't be the label and uri, etc.

Simple use explanation: You can list the endpoints simply by key that responds to the relevant `api_links` key.

Complex use explanation: In the `use` parameter, you specify what the key is, and then you can specify the label to show up on the frontend in the `label` tag.

### API Links

Simple use

````
'api_links' => [
    'endpoint_1_key' => 'http://example.com/example?key=--user_key--&output=--output--',
    'endpoint_2_key' => 'http://example.com/example?key=--user_key--&output=--output--',
    'endpoint_3_key' => 'http://example.com/example?key=--user_key--&output=--output--',
    'endpoint_4_key' => 'http://example.com/example?key=--user_key--&output=--output--',
    'endpoint_5_key' => 'http://example.com/example?key=--user_key--&output=--output--',
    'endpoint_6_key' => [
        'uri' => 'http://example.com/example?key=--user_key--&recipe=--recipe--&output=--output--',
        'requires' => [
            'user_key',
            'recipe',
            'output'
        ]
    ],
    'endpoint_7_key' => 'http://example.com/example?key=--user_key--&output=--output--',
],
````

Complex Use

````
'api_links' => [
    'endpoint_1_key' => [
        'collection_metadata' => [
            'uri' => '--base_url--/collections/46343',
            'label' => 'Collection Metadata',
            'requires' => [
                'base_url'
            ]
        ],
        'items' => [
            'uri' => '--base_url--/collections/46343/items',
            'label' => 'Items',
            'requires' => [
                'base_url'
            ]
        ],
        'items_metadata' => [
            'uri' => '--base_url--/collections/46343/items/--item_id--',
            'label' => 'Item Metadata',
            'requires' => [
                'base_url',
                'item_id'
            ]
        ],
        'total' => [
            'uri' => '--base_url--/collections/46343/_total',
            'label' => 'Total Results Count',
            'requires' => [
                'base_url'
            ]
        ],
    ],
    'endpoint_2_key' => [
````

The `api_links` is to specify the actual URI's for the endpoints. For the URI you can specify this by just passing it through as a string, or you can pass through an array with a custom `requires` key for just that `URI`.

When it generates the API links, it will 'build' these `uri's` to the full string. Remember, whatever is in the `requires` array must be available in the root of the api.

