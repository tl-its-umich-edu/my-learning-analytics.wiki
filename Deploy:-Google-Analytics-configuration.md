My Learning Analytics can be configured to send Google Analytics events when users visit different pages,
using [Google Analytics 4](https://support.google.com/analytics/answer/10089681?hl=en). To set up this feature, perform the following steps:

1. [Set up a Google Analytics account and property](https://support.google.com/analytics/answer/9304153?hl=en&ref_topic=9303319)
for your application's domain.

2. Find the [Measurement ID for your Data Stream](https://support.google.com/analytics/answer/9539598#find-G-ID), and use it in the `"GA_ID"` setting in the `env.hjson` file
(see the [Configuration](https://github.com/tl-its-umich-edu/my-learning-analytics/blob/master/docs/configuration.md) doc for more info).

3. Update the Content Security Policy settings you are using in `env.hjson` under `"CSP"` to match what is in [the sample configuration file](https://github.com/tl-its-umich-edu/my-learning-analytics/blob/5c57e168fb9b5123286cfb96ca425cf939767c9b/config/env_sample.hjson#L26-L51).
    > **Note**: If you are migrating from Universal Analytics,
    > specifically values for the `"SCRIPT_SRC"`, `"IMG_SRC"`, `"CONNECT_SRC"`, and `"INCLUDE_NONCE_IN"` keys need to be updated.