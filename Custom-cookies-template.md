### Objectives for this page
* Explain what this feature is
* Explain how to set up the required cookies.json file
* Show how to enable custom cookies template

### What is a custom request template?
Just like a custom request template, a custom cookies template is a template used in every request. However, now, it contains user-defined cookies and these cookies will be sent together with the rest of the request to server each attempt.

### Setting up `cookies.json`
Before you even start BruteProxy, you must set up the external file. This file *must* be located in the BruteProxy root directory (just as `request.json`). Also, the `cookies.json` has the exact same structure and syntax as `request.json`, so for more explanation, take a look at the Custom request template article on the wiki.
**Just keep in mind that unlike in `request.json`, you *CAN NOT* use variables (like $password$ or $username_parameter$, etc.) in this file**

Default `cookies.json` file that comes with the fresh installation of BruteProxy looks like this:

![default-cookies](https://i.imgur.com/lI3k5G1.png)

You can add more cookies if you like, `cookies.json` holds the same syntax as `request.json`, so check out [this article](https://github.com/esec-exploits/bruteproxy.py/wiki/Custom-request-template#setting-up-requestjson-file) for more about this syntax. As mentioned above, the only difference is that you *can not* use variables.

### Enabling custom cookies inside BruteProxy
When you've set up `cookies.json`, open the BruteProxy console, set everything up, and just before running the attack, enable custom cookies template by setting `cookies` parameter to `True`:
```sh
BP.py> set cookies True
```

Then, just run the attack by `run` and now, with every request, your cookies will be sent too!