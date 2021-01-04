### Objectives for this page
* Explain what this feature is
* Explain how to set up the required files and settings

### What is a custom request template?
Custom request template (or custom request) is a new feature introduced with *b1.1.0*, which allows you to customize the request that is sent every try BruteProxy makes to the server. Using your custom text with the combination with custom variables, the custom request is a rather unique feature or brute-forcing, that will come in handy when working with bit more secured targets, that are using other parameters besides username and password. On this wiki page, you will learn how to set up and use this feature efficiently and with ease.

### Setting up request.json file
Before you even start BruteProxy, you must set up the `request.json` file. This file contains the request template and is located in the BruteProxy installation root directory (where the `BruteProxy.py` file and `Modules` folder is located). Note that if you have *b1.1.0* or higher, the `request.json` will be there already. The basic, default custom request template that you'll get with fresh installation looks like this:

![request_json_default](https://i.imgur.com/bpiSqzk.png)

**Individual parts explained:**
* `"additional_paramter"` - request's parameter names
* `"$username$"`, `"$password$"`, `"$username_parameter$"`, `"$password_parameter$"` and `"someValue"` - request's values assigned to parameters

#### Currently available variables in `request.json`
* `$username$` - replaced by `username` parameter set up in BruteProxy
* `$password$` - replaced by current password that is used in current try
* `$username_parameter$` - replaced by `username_parameter` value set up in BruteProxy
* `$password_parameter$` - replaced by `password_parameter` value set up in BruteProxy

**Basic structure of custom request template:**
```
{"<username_parameter_name> or $username_parameter$": "$username$", "<password_parameter_name> or $password_parameter$": "$password$", <additional parameters, divided by commas}
```

The additional parameters look like this: parameter name in double-quotes (`"`) followed by a colon followed by the value in double-quotes (`"`), for example:
```
"submit_check": "checked"
```
Keep in mind that BruteProxy only accepts double quotes and that individual parameter name & value pairs must be divided by commas, and that everything must be wrapped inside braces (`{` and `}`), as is shown in the default example. You can use as many custom parameters as you want, right now, there is not any limitation on the BruteProxy side.

### Setting up the settings parameter inside BruteProxy
Once the `request.json` file is set up correctly, go ahead and fire up BruteProxy by executing
```sh
$ sudo python3 BruteProxy.py
```
inside BruteProxy installation folder (where the `BruteProxy.py` file and `Modules` folder is located).

When the BruteProxy will fire up, make sure you have the latest version. Your current version state (latest, outdated, or dev version) is shown right at the start, after motd. Now set up your target, username, etc. like usual. Then, before executing the `run` command, you must set the `custom_request` parameter to `True`, using this command:
```sh
BP.py> set custom_request True
```

After this, you can run the attack by
```sh
BP.py> run
```
and the BruteProxy will start sending the custom request created in `request.json`. 