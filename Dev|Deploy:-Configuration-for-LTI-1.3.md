# 🚧 Under Construction

This document is for a new feature of MyLA, LTI v1.3 support.  It has mostly been used in development environments on developers' local computers.  As such, although this document covers everything necessary for configuring it in production environments, most of the examples herein have development values.

The intention is to continue updating this document so that its first section(s) are for configuring MyLA for production environments and later section(s) for development.

Your patience while these updates are made is appreciated.  Your feedback is welcome.

# Dev: Install Server

LTI 1.3 requires the LMS client to contact the tool server.  That means when MyLA runs on a computer in a development environment, it needs to be available online in a way that the LMS can contact it via HTTPS.  There are a number of ways that can be accomplished, but the easiest is to install [ngrok](https://ngrok.com/) and run it.  It will dynamically create a hostname for the application and give a URL for it that can be accessed anywhere online.  Requests to that URL will be forwarded to the local computer through a network tunnel.

* Follow the installation instructions on the [ngrok download page](https://ngrok.com/download).

  * Alternate installation methods (may not be officially supported by ngrok.com):

    ```sh
    # using Homebrew on macOS
    brew cask install ngrok
    
    # using npm
    npm install ngrok
    ```

* Start MyLA on the local computer using Docker: 

  ```sh
  docker-compose up
  ```

  It runs on port 5001 by default.

* Start a ngrok forwarding tunnel:
  ```sh
  ngrok http 5001
  ```
  
  > 💡 – ngrok's "http" tunnel automatically handles both HTTP and HTTPS.
  
  While ngrok runs, it offers some helpful troubleshooting and debugging interfaces:
  
  * https://dashboard.ngrok.com/status/tunnels – Shows the active forwarding tunnels for the local computer.  This requires free registration with ngrok.com.  Additional features become available with a paid registration.
  
  * http://127.0.0.1:4040 – View the incoming requests and inspect them.
  
  * To programmatically get the URL of the first running tunnel:
  
    ```sh
    # if jq is installed
    curl --silent http://127.0.0.1:4040/api/tunnels | jq -r '.tunnels[0].public_url'
    
    # without jq
    curl -s http://127.0.0.1:4040/api/tunnels | sed 's/^.*"public_url":"\([^"]*\)".*$/\1/'
    ```



# Configure MyLA

Define or update the MyLA settings required for LTI support.

  * This assumes you've setup MyLA according to the README first
  * Configure ALLOWED_HOSTS to add ".ngrok.io" to the array like

```    json
"ALLOWED_HOSTS": [
        "127.0.0.1",
        "localhost",
        ".ngrok.io"
    ],
```

# Generate Keys

The Python program below generates public and private RS256 key pair, then uses the public key to generate a public JWKS.  Run it to produce the following key files:

* `private.pem`
* `public.pem`
* `public-jwk.json`

```python
# Prerequisites:
#   pip install pycryptodome
#   pip install jwcrypto
import json

from Crypto.PublicKey import RSA
from jwcrypto.jwk import jwk

private_key_output_filename = 'private.pem'
public_key_output_filename = 'public.pem'
jwk_output_filename = 'public-jwk.json'

print('Generating private and public keys...')
key = RSA.generate(4096)

print('Preparing private and public key strings...')
private_key = key.exportKey()
public_key = key.publickey().exportKey()

print(f'Writing private key to file "{private_key_output_filename}"...')
with open(private_key_output_filename, 'w') as f:
    f.writelines((private_key.decode('utf-8'), '\n'))

print(f'Writing public key to file "{public_key_output_filename}"...')
with open(public_key_output_filename, 'w') as f:
    f.writelines((public_key.decode('utf-8'), '\n'))

jwk_obj = jwk.from_pem(public_key)
public_jwk = json.loads(jwk_obj.export_public())
public_jwk['alg'] = 'RS256'
public_jwk['use'] = 'sig'

print(f'Writing JWK to file "{jwk_output_filename}"...')
with open(jwk_output_filename, 'w') as f:
    f.writelines((json.dumps(public_jwk), '\n'))
```

Install the generated key files in the same directory as the `env.json` configuration file for MyLA.

When configuring MyLA's LTI support, either the public key `public.pem` or the JWK `public-jwk.json` may be used.  This will be explained more below.

# Configure security settings

* The CSP block of the settings can be copied and should work "as-is". ngrok.io is part of those settings but would change for your production server.
* Change `"REPORT_ONLY"` to false if there are no console errors in your browser when testing
* You'll also need `"CSRF_COOKIE_SECURE": true` when running on HTTPS.

# Configure LTI settings

**_NOTE_** – The hostname `dda4c7f9ba7f.ngrok.io` appears several times in the following configuration settings. It must be replaced with the hostname of the computer on which MyLA is being tested.


* There are a number of LTI settings including 
  * `"STUDENT_DASHBOARD_LTI" : true`  
    This setting enables LTI support.

* Create Developer keys (Go to Canvas "Key Settings" page, following [these instructions](https://community.canvaslms.com/t5/Admin-Guide/How-do-I-configure-an-LTI-key-for-an-account/ta-p/140))
* Use **_ONE_** of the two following sections, "Manual Entry" or "Paste JSON"
* Manual Entry method
    * Redirect URIs: `https://dda4c7f9ba7f.ngrok.io/lti/launch/`
    * Target Link URI: `https://dda4c7f9ba7f.ngrok.io/lti/launch/`
    * OpenID Connect Initiation Url: `https://dda4c7f9ba7f.ngrok.io/lti/login/`
    * JWK Method: Public JWK URL
      
      * Public JWK URL: `https://dda4c7f9ba7f.ngrok.io/lti/jwks/`
    * LTI Advantage Services: **Enable all toggles**
    * Additional Settings
      
    * Domain: `dda4c7f9ba7f.ngrok.io`
  * Additional Settings Custom Fields
    
          ```
          user_username=$User.username
          canvas_user_id=$Canvas.user.id
          canvas_course_id=$Canvas.course.id
      ```
      
      * Privacy Level: Public
    * Placements: Choose **"Course Navigation"** only, remove any others added by default
      * Course Navigation section
       * Target Link URI: `https://dda4c7f9ba7f.ngrok.io/lti/launch/`  
      
    * Click the "Save" button
    * Find the new key and click the pencil icon to edit it.
    * Select the "Paste JSON" method if it's not selected already
    * In the "LTI 1.3 Configuration" field, find the "placements" array
    ```
* In that array, add the following to the first object:  
  
        ```
        "default": "disabled",
        ```
        
        That will prevent the tool from being installed in courses by default.
    
* Paste JSON method
  * Change the following JSON replacing the 4 instances of dda4c7f9ba7f.ngrok.io with whatever your hostname is
  * The redirect URI on the left would still be https://dda4c7f9ba7f.ngrok.io/lti/launch/ (Also replaced with your hostname)
  * You may also want to change the title in this JSON
  * Make the replacements after copying the following JSON and paste into the "LTI 1.3 Configuration" field

      ```json
      {
          "title": "My Learning Analytics Test",
          "scopes": [
              "https://purl.imsglobal.org/spec/lti-ags/scope/lineitem",
              "https://purl.imsglobal.org/spec/lti-ags/scope/lineitem.readonly",
              "https://purl.imsglobal.org/spec/lti-ags/scope/result.readonly",
              "https://purl.imsglobal.org/spec/lti-ags/scope/score",
              "https://purl.imsglobal.org/spec/lti-nrps/scope/contextmembership.readonly",
              "https://canvas.instructure.com/lti/public_jwk/scope/update",
              "https://canvas.instructure.com/lti/account_lookup/scope/show",
              "https://canvas.instructure.com/lti/data_services/scope/create",
              "https://canvas.instructure.com/lti/data_services/scope/show",
              "https://canvas.instructure.com/lti/data_services/scope/update",
              "https://canvas.instructure.com/lti/data_services/scope/list",
              "https://canvas.instructure.com/lti/data_services/scope/destroy",
              "https://canvas.instructure.com/lti/data_services/scope/list_event_types",
              "https://canvas.instructure.com/lti/feature_flags/scope/show"
          ],
          "extensions": [
              {
                  "domain": "dda4c7f9ba7f.ngrok.io",
                  "platform": "canvas.instructure.com",
                  "settings": {
                      "platform": "canvas.instructure.com",
                      "placements": [
                          {
                              "default": "disabled",
                              "placement": "course_navigation",
                              "message_type": "LtiResourceLinkRequest",
                              "target_link_uri": "https://dda4c7f9ba7f.ngrok.io/lti/launch/"
                          }
                      ]
                  },
                  "privacy_level": "public"
              }
          ],
          "public_jwk": {},
          "description": "This is LTI key for LTI1.3",
          "custom_fields": {
              "user_username": "$User.username",
              "canvas_user_id": "$Canvas.user.id",
              "canvas_course_id": "$Canvas.course.id"
          },
          "public_jwk_url": "https://dda4c7f9ba7f.ngrok.io/lti/jwks/",
          "target_link_uri": "https://dda4c7f9ba7f.ngrok.io/lti/launch/",
          "oidc_initiation_url": "https://dda4c7f9ba7f.ngrok.io/lti/login/"
      }
      ```

* Change "State" from OFF to ON for the new created key
* Install the LTI APP to your course/subaccount/root account as you like, since with the default: disabled option the tool won't enabled in course navigation
* Create new External App: "Settings -> Apps -> +App"
* Choose "Configuration Type: by ClientID"
* Insert "ClientID" from the created Key (value from Details column)
* Update settings in `LTI_CONFIG` section of `env.json`

    > 💡 – Use the  public-jwk.json key file during the Canvas LTI dev
    > Key configuration. There is an option JWK Method by Public JWK or
    > Public JWK URL. If you choose Public JWK, paste the content of the
    > public-jwk.json or if you chose Public JWK URL chose option like
    > this https://dda4c7f9ba7f.ngrok.io/lti/jwks/

    ```json
    "https://canvas.instructure.com": [
      {
        "/* requests without ID from this platform use this config by default": "*/",
        "default": true,
        
        "/* from Canvas: Developer Keys -> value from Details column": "*/",
        "client_id": "10000000000004",
        
        "/* static auth_login_url URL from this platform": "*/",
        "auth_login_url": "http://canvas.instructure.com/api/lti/authorize_redirect",
    
        "/* static auth_token_url URL from this platform": "*/",
        "auth_token_url": "http://canvas.instructure.com/login/oauth2/token",
        
        "/* static URL to get public key from this platform": "*/",
        "key_set_url": "http://canvas.instructure.com/api/lti/security/jwks",
        
        "/* instead of fetch key_set_url every launch we may just insert static JWKS here": "*/",
        "key_set": null,
        
        "/* this tool's private key ": "*/",
        "private_key_file": "/secrets/private.pem",
        
        "/* this tool's public key ": "*/",
        "public_key_file": "/secrets/public.pem",
        
        "/* Go to Canvas where this tool installed, click on the setting button (a gear icon, similar to '⚙️'), click 'Deployment Id', copy it, and paste here": "*/",
        "deployment_ids": [
          "6:8865aa05b4b79b64a91a86042e43af5ea8ae79eb"
        ]
      }
    ]
    ```

    

* Enable the LTI in the Course navigation, depending on where you have installed the LTI tool (course, root account, or subaccount) 
  * Go to the course where MyLA was installed
  * Settings -> Navigation
  * Enable the MyLA tool and save
  * Tool will appear in left navigation    

**_After the configuration changes are complete, the MyLA Docker pods will probably need to be restarted in order for them to take effect._**

# Testing

After launch the tool from course navigation if the course doesn't exits in MyLA DB it will be created only by instructor and MyLA Django admin's only and UI may display message something like "Course data is not pulled in yet" Make yourself as admin locally by going to `django_auth` table and change the `is_superuser` column value to 1. Run the cron the course data will be pulled in and when the LTI launched you should get see courses view page
Then if you "Act as a User" in that course in Canvas, click the link in the Navigation you should be able to get right in.

When developing locally with ngrok and webpack watch mode the initial launch takes time since the `main-*.js` is not compressed in watch mode. This shouldn't be an issue when running in prod mode 

## pylti1.3 module
MyLA uses a third party module that implements LTI 1.3 workflows and validation. See the [pylti1.3 GitHub repo](https://github.com/dmitry-viskov/pylti1.3) for additional documentation.
