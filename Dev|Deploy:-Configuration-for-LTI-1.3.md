# 🚧 Under Construction

This document is for a new feature of MyLA, LTI v1.3 support.  It has mostly been used in development environments on developers' local computers.  As such, although this document covers everything necessary for configuring it in production environments, most of the examples herein have development values.

The intention is to continue updating this document so that its first section(s) are for configuring MyLA for production environments and later section(s) for development.

Your patience while these updates are made is appreciated.  Your feedback is welcome.

# For local testing install ngrok

ngrok is a utility to direct Internet queries to a dynamic address to be redirected to a specified port number on your computer.  This is required so Canvas can refer to your localhost with an HTTPS link.

  * On macOS you can install with homebrew `brew cask install ngrok` or with their package.
  * It looks like `npm install -g ngrok` might also work
* Start ngrok with `ngrok http 5001`
  * This forwards HTTP requests to 5001, it will have a bunch of logging information.
  * It also opens a helpful request inspection interface to aid with debugging at http://localhost:4040
# Configure MyLA

Define or update the MyLA settings required for LTI support.

  * This assumes you've setup MyLA according to the README first
  * Configure ALLOWED_HOSTS to add ".ngrok.io" to the array like

```    
"ALLOWED_HOSTS": [
        "127.0.0.1",
        "localhost",
        ".ngrok.io"
    ],
```

# Generate Keys

The Python program below generates public and private RS256 key pair, then uses the public key to generate a public JWKS.  Run it to produce the following key files:

* `jwtRS256.key`
* `jwtRS256.key.pub`
* `public.jwk.json`

```python
# Prerequisites:
#   pip install pycryptodome
#   pip install jwcrypto
import json

from Crypto.PublicKey import RSA
from jwcrypto.jwk import jwk

private_key_output_filename = 'jwtRS256.key'
public_key_output_filename = private_key_output_filename + '.pub'
jwk_output_filename = 'public.jwk.json'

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

## ⚠️ Problem: Where do key files go?

* After the various key files are generated, where should they be installed to be accessible by the application?
* The public and private key file names generated are `jwtRS256.key` and `jwtRS256.key.pub`, but the only key file names mentioned in the config file are `private.key` and `public.key`.  Are these the same files?
* The JWK file name `public.jwk.json` is never mentioned in the config file. Is it ever used?  Where?  How?

<!-- The following are the old sections about generating keys.  Remove them once additional confirmation of new key generation program has been received. -->
<!--
# Generating your own public and private JWT RS256 key

Generate a public and private JWT RS256 key pair.

## Using shell utilities

```
# Use "-P" option to create without passphrase
ssh-keygen -t rsa -b 4096 -P '' -m PEM -f jwtRS256.key
openssl rsa -in jwtRS256.key -pubout -outform PEM -out jwtRS256.key.pub
cat jwtRS256.key
cat jwtRS256.key.pub
```

## Using Python

The key pair generation can be done using Python with the pycryptodome module.

```python
# Prerequisite: pip install pycryptodome
from Crypto.PublicKey import RSA

key = RSA.generate(4096)
private_key = key.exportKey()
public_key = key.publickey().exportKey()
```

# Generate Public JWKS

```python
# Prerequisite: pip install jwcrypto
import json
from jwcrypto.jwk import jwk

jwks_output_filename = 'public.jwk.json'

with open('jwtRS256.key.pub') as f:
    public_key = f.read()

jwk_obj = jwk.from_pem(public_key.encode('utf-8'))
public_jwk = json.loads(jwk_obj.export_public())
public_jwk['alg'] = 'RS256'
public_jwk['use'] = 'sig'

print(f'Writing to file "{jwks_output_filename}"...')
with open(jwks_output_filename, 'w') as f:
    f.writelines((json.dumps(public_jwk), '\n'))
```

Save the print output to `public.jwk.json`
-->
<!-- End of old keygen section -->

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
  * Copy the following JSON and paste into the "LTI 1.3 Configuration" field

      ```json
      {
          "title": "TestLTI3",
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
* Install the LTI APP to your course/subaccount/root account as you like, since with the default: diabled option the tool won't enabled in course navigation
* Create new External App: "Settings -> Apps -> +App"
* Choose "Configuration Type: by ClientID"
* Insert "ClientID" from the created Key (value from Details column)
* Update settings in `LTI_CONFIG` section of `env.json`

    ```json
    "https://canvas.instructure.com": [{
    "default": true,
    
    // from Canvas: Developer Keys -> value from Details column
    "client_id": "10000000000004",
    
    // static URL
    "auth_login_url": "http://canvas.instructure.com/api/lti/authorize_redirect",
    
    // static URL
    "auth_token_url": "http://canvas.instructure.com/login/oauth2/token",  
    
    // static URL to get Platform's public key
    "key_set_url": "http://canvas.instructure.com/api/lti/security/jwks",
    
    // instead of fetch key_set_url every launch we may just insert static JWKS here
    "key_set": null,
    
    // Tool's private key 
    "private_key_file": "/secrets/private.key",
    
    // Tool's public key 
    "public_key_file": "/secrets/public.key",
    
    // copy deployment ID. Go To Canvas external App where installed, click on the setting button (a gear icon, similar to "⚙️") and click "Deployment Id"
    "deployment_ids": ["6:8865aa05b4b79b64a91a86042e43af5ea8ae79eb"]
    }]
    ```

* Enable the LTI from the Course navigation, depending on where you have installed the LTI tool (course, root account, or subaccount) 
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
