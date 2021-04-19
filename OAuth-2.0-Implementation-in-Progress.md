**This implementation is incomplete** <br>
We started work to allow users of StreetCard to connect with their OpenEpic login accounts using OAuth 2.0

## Step 1: Use Dev link for OAuth development with OpenEpic
- [Dev Login page](https://signin.epic.com/adfs/ls/?wa=wsignin1.0&wtrealm=https%3a%2f%2ffhir.epic.com%2f&wctx=rm%3d0%26id%3dpassive%26ru%3d%252fAccount%252fSignIn%253freturnUrl%253d%25252fDeveloper%25252fEdit%25253fappId%25253d8761&wct=2021-04-19T21%3a58%3a56Z&wreply=https%3a%2f%2ffhir.epic.com%2f&client-request-id=f52c8310-abea-4aa5-ab77-0080030000d9&RedirectToIdentityProvider=AD+Authority)
- Get current login credentials from Laura (Laura Prendergast prenderl04@yahoo.com)

## Step 2: Locate the file ClientPersonalInfo.js file
- Path: _Frontend -> src -> ClientPersonalInfo.js_ <br>
This is where the code is for the pop up to connect and where the OAuth request is sent.

- React pop up (Line 8)
```
import OauthPopup from 'react-oauth-popup'
```
- When Launched (Line 12):
```
const OAuthOnCode = (code, params) => {
    if(code != state)
    {
        console.log("Not matching state");
    }

    console.log("OAuth Code: ", code);
    console.log("OAuth Params: ", params);
}

const OAuthOnClose = () => {
    console.log('OAuthOnClose')
}
```
- Our URL
```
        var OAUTH_url = "https://fhir.epic.com/interconnect-fhir-oauth/oauth2/authorize?scope=launch&response_type=code&redirect_uri=http://localhost&client_id=186c09d3-8833-4ab0-a9b4-1ee3a8845b9d";

```
## Step 3: Use test login to get access token


### More resources
- [FHIR documentation](https://fhir.epic.com/Documentation?docId=oauth2)
- [OAuth Documentation](http://dev.patientsknowbest.com/home/oauth2)
- [Framework Documentation](https://auth0.com/docs/protocols/protocol-oauth2)