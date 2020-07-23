# Install ngrok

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

# Configure security settings
  * The CSP block of the settings can be copied and should work "as-is". ngrok.io is part of those settings but would change for your production server.
  * Change `"REPORT_ONLY"` to false if there are no console errors in your browser when testing
  * You'll also need `"CSRF_COOKIE_SECURE": true` when running on HTTPS.

# Configure LTI settings
  * There are a number of LTI settings including 
    * `"STUDENT_DASHBOARD_LTI" : true`
      * This setting actually turns it on
    * Creating Developer keys go to Canvas 
       
   

After the configuration changes are complete, the MyLA Docker pods will probably need to be restarted in order for them to take effect.
