Welcome to the ci-twitter wiki! Here we have the detailed documentation for all the functions the Twitter library class exposes.

## Twitter Class ##

__Method:__ ```initialize($params)```

| Parameter              | Description                                                  |
| ---------------------- | ------------------------------------------------------------ |
| ```$params (array)```  | An associative array of values for initializing the library. |

__Returns__: Null

__Example__:

```php
$params = array(
  "api_key"             => "api_key_here",
  "api_secret_key"      => "api_secret_key_here",
  "access_token"        => "access_token_here",
  "access_token_secret" => "access_token_secret_here",
  "verify_host"         => true
);
$this->twitter->initialize($params);
```
You can also pass this array when loading the library.

----

__Method:__ ```setAccessToken($access_token)```

| Parameter                     | Description                                                              |
| ----------------------------- | ------------------------------------------------------------------------ |
| ```$access_token (string)```  | The access token for the twitter account you intend to act on behalf of. |

__Ruturns__: Null

__Example__:

```php
$this->twitter->setAccessToken("6253282-eWudHldSbIaelX7swmsiHImEL4KinwaGloHANdrY");
```

----

__Method:__ ```setAccessTokenSecret($access_token_secret)```

| Parameter                     | Description                                                              |
| ----------------------------- | ------------------------------------------------------------------------ |
| ```$access_token_secret (string)```  | The access token secret for the twitter account you intend to act on behalf of. |

__Ruturns__: Null

__Example__:

```php
$this->twitter->setAccessTokenSecret("afd53vd6637ur7s8ufsjf9sfffjsrssnljnvlss");
```