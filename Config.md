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