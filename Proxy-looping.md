### Objectives for this page
* Explain what this feature is
* How to set up the proxies file
* Explain how to properly set up this feature

### What is proxy looping?
In order to provide you some anonymity and also to bypass some protections in some cases, BruteProxy has this handy feature. Basically, you provide a special `.txt` file to BruteProxy containing how many proxies you want, and BruteProxy will every defined attempt switch through this proxylist and pick other proxy server and will send a request via that server. There are advantages and disadvantages to this approach, but it hardly depends on the quality, type, and fastness of your proxies. Of course, BruteProxy can be used without this feature, and in fact, this feature is disabled by default.

**Two problems you can face while using this feature and have to keep them in mind:**
* Slower speed of attack. Proxies will *always* add some delay to your request, so the overall speed of attack will decrease - you can counter that by increasing the `threads` number, check out the Multi-threading feature.
* Failed attempts. Hardly depends on how your proxies are set up. For example, even that I was using proxies from a well-known provider, my request got banned after 30 attempts on some proxies, just because I've made a request to a specific URL a lot of times in a row. But this depends on your provider, so make sure you know that this wouldn't happen before you buy them.

*Please note that these problems are out of our reach and we can't do anything about them.*

#### You MUST use paid (premium) proxies - with "Google" support - meaning they have access to the internet and World Wide Web. Those free proxies will *not* work, as they haven't got any internet access

### Setting up the file containing proxies (proxylist)
Proxylist is the list of proxies - just like in wordlist, on each line, it contains one proxy. Syntax of one line of a proxy **without username & password pair**:
```
<proxy-type> <proxy-ipv4-address>:<proxy-port>
```
For example:
```
https 1.1.1.0:443
```

Syntax of one line of a proxy **with username & password pair**:
```
<proxy-type> <username>:<password>@<proxy-ipv4-address>:<proxy-port>
```
For example:
```
http john:mysecretPwd4@1.1.0.0:80
```

**Supported values for `<proxy-type>` are `http` and `https`**

Now, you can put how many lines of these in one `.txt` file as you want - you can even combine password-protected and non-password-protected proxies, HTTP, or https proxies in one file, it really doesn't matter! A short example of proxylist:
```
https user:pwD6!@102.221.102.2:1021
http 192.11.12.1:80
http smith:foobar@201.99.20.1:9221
https 91.20.22.22:443
http tom:S3cPass!@1.1.30.33:9001
```

Now, save this proxylist however you want and name it however you want, you will provide a path to this list later on!

### Setting up proxy-looping inside BruteProxy
Now that you have got ready your proxylist, fire up BruteProxy, set up all values and then, enable proxy-looping by setting the `proxylooping` parameter to `True`:
```sh
BP.py> set proxylooping True
```
Then, set the `proxylist` parameter to the path to the proxylist, for example:
```sh
BP.py> set proxylist /home/user/proxies/proxylist.txt
```
And then, tell the BruteProxy after how many attempts do you want the proxy to be changed by setting `proxychange` parameter. For example, if you want to change the proxy after every 5th attempt, type:
```sh
BP.py> set proxychange 5
```
and so on...

Once these 3 parameters are set up, everything needed for proxy-looping is done and you can begin the attack by executing `run`. Before that, you can verify that everything was set up by typing `values`. Enjoy!