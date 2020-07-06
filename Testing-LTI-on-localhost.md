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
    * `"PYLTI_CONFIG_CONSUMERS": {"test_key": {"secret": "test_secret"}},`
      * These values of test_key is the actual key you'll put into Canvas and test_secret is the secret. You should change these.
    * The other LTI settings aren't required to be changed for Canvas

After the configuration changes are complete, the MyLA Docker pods will probably need to be restarted in order for them to take effect.

Now try to test it! 
* Go to the [XML Config Builder](https://www.edu-apps.org/build_xml.html). 
* Fill in the name, id, description to whatever you want. 
* The launch URL would look like: [`https://8j94a1326.ngrok.io/lti/auth/`](https://8j94a1326.ngrok.io/lti/auth/)  
  Where "`8j94a1326`" should be replaced with the ngrok ID assigned to your computer.
* Launch Privacy needs to be Public
* Then extensions should probably be Course navigation, leaving the rest as is

Generate the XML, copy and paste the output (Firefox might have an issue copying) and use that to add a new LTI tool to a course or globally. 

Now to get MyLA to work though this launch you'll have to add it to a course that exists in the local database otherwise you'll get a **"Something went wrong"** error. The instructions for this are on the main README, but basically you have to login as an admin and add the course (or use the command line manage.py commands). 

After the course is added added you'll also need to run the cron so it pulls in the users for that course. (Also in the main README) Then if you "Act as a User" in that course in Canvas, click the link in the Navigation you should be able to get right in.