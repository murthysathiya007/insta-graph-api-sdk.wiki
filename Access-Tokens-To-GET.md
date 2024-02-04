*Login: Users log in via the Facebook login dialog.**
*Redirect: Facebook sends users back to your redirect URI with a 'code' variable in the URL.**
*Exchange Code: Use the 'code' to obtain an access token.**
*Debug Token: Verify permissions and debug access tokens.**
*Revoke Permissions: If needed, revoke permissions on the access token.**

***
# Facebook Login Dialog

Create a link for users to log in with Facebook by clicking. Upon logging in, Facebook will direct them to a specified redirect URI. Ensure that this redirect URI is added to the "Valid OAuth Redirect URIs" in your app's Facebook Login settings.

```
use Instagram\FacebookLogin\FacebookLogin;

$config = array(
    'app_id' => '<FB_APP_ID>', // facebook app id
    'app_secret' => '<FB_APP_SECRET>', // facebook app secret
);

// uri facebook will send the user to after they login
$redirectUri = 'https://path/to/fb/login/redirect.php';

$permissions = array(
    'instagram_basic',
    'instagram_content_publish', 
    'instagram_manage_insights', 
    'instagram_manage_comments',
    'pages_show_list', 
    'ads_management', 
    'business_management', 
    'pages_read_engagement'
);

$facebookLogin = new FacebookLogin( $config );

printf '<a href="' . $facebookLogin->getLoginDialogUrl( $redirectUri, $permissions ) . '">' .
    'Log in with Facebook' .
'</a>';
```

# Get Access Token From Code 

After the user logs in via Facebook, they are redirected to your specified URI with an appended code. In the given example, Facebook redirects users to "https://path/to/fb/login/redirect.php?code={code}". This code can then be exchanged for an access token in your application.

```
use Instagram\AccessToken\AccessToken;

$config = array( // instantiation config params
    'app_id' => '<FB_APP_ID>', // facebook app id
    'app_secret' => '<FB_APP_SECRET>', // facebook app secret
);

// this redirect uri in order to exchange our code for a token
$redirectUri = 'https://path/to/fb/login/redirect.php?code="sample"';

$accessToken = new AccessToken( $config );

// exchange our code for an access token
$newToken = $accessToken->getAccessTokenFromCode( $_GET['code'], $redirectUri );
        
if ( !$accessToken->isLongLived() ) { // check if our access token is short lived (expires in hours)
    // exchange the short lived token for a long lived token which last about 60 days
    $newToken = $accessToken->getLongLivedAccessToken( $newToken['access_token'] );
}
```

