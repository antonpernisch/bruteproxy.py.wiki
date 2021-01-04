## Installation

### Pre-requirements
**To check if Python3 is installed:**

Before you start installing requirements, make sure you have installed Python3 by typing
```sh
$ python3 --version
```
If you get `Python 3.x.x` as a response, Python3 **is** installed. However, if not and you'll get an error message that the command is unknown, just type:
```sh
$ sudo apt install python3.8
```
and you should be fine. If not, please do a small research on how to install Python3, focus of this article is not an installation of Python3.

**To check if pip is installed:**
1. Type:
```sh
$ sudo apt install python3-pip
```
2. Follow the installation instructions (if any)
3. After the installation is done, execute:
```sh
$ sudo apt-get update
```
4. pip should be installed by now.

### BruteProxy.py installation from GitHub
1. Make sure that you have installed everything mentioned above.
2. Go to your terminal and navigate to the directory where BruteProxy.py will be installed (*Note that `git clone` will make its own directory where it'll put files from GitHub, so keep that in mind*)
3. Once you're in the right directory, type:
```sh
$ sudo git clone https://github.com/esec-exploits/bruteproxy.py.git
```
4. When the installation will complete, you've successfully installed the BruteProxy.py framework! Before you start using it, you have to install requirements, just look at the next section Installing requirements. To continue and learn how to use the framework after installing requirements, proceed to Getting started.

### Installing requirements
Once you have completed installation from GitHub using the `git clone` command, you will notice a new folder in your location, name of that folder should be `bruteproxy.py` (don't be confused that name ends with *.py* as if it's a Python file, it's a folder). Now go ahead and navigate to that folder by executing
```sh
$ cd bruteproxy.py
```
Then just type:
```sh
$ pip install -r requirements.txt
```
After this process will end, you've successfully installed everything needed for the BruteProxy.py framework. You can check what version you have installed, or just check if everything has been installed correctly by typing
```sh
$ sudo python3 BruteProxy.py -version
```

## Getting started
Now to start the BruteProxy.py console, type *(you have to be in the folder where you installed the BruteProxy.py framework, there should be located a file named `BruteProxy.py`)*
```sh
$ sudo python3 BruteProxy.py
```

And just like so, you've started BruteProxy.py! Take a look at Basic usage to see how to use it.

## Basic usage
After we have stared BruteProxy.py framework, something like this should come up:

![motd_screenshot](https://i.imgur.com/OsdAXMT.png)

Now, typing
```sh
BP.py> help
```
will show every command you can use inside the BruteProxy.py console. You can exit the console by pressing Ctrl+C or by typing
```sh
BP.py> exit
```

**Let's take a quick peek on how to set up arguments and start an attack:**
Firstly, before you execute the attack, you must make sure that all required values are set up correctly. To show what values are currently assigned, execute the `values` command, just like so:
```sh
BP.py> values
```
you will get something like this:

![values_screenshot](https://i.imgur.com/fDAkYYf.png)

We can see that right now (after just starting the framework), some values are unset and some have default values on them. Let's fix that using `set` command. Syntax of this command is `set <parameter to set> <value to be set up>`. You can display all available parameters by executing `set options`. However, here, we'll show how to set up required parameters, that are essential before running the attack.

**Other parameters shown in `values` are parameters for individual features. More about them is in the Features section on the wiki.**

### target
**Usage:**
```sh
BP.py> set target <URL/IPv4 address>
```
target is the address of the script that we are attacking. You can attack by GET or POST - HTTP or HTTPS methods and you have the option to customize the request however you want - just take a look at the *Customizing request* article on the wiki. Note that value here can be URL with a domain name or IPv4 address, but both of them **must** start with `http://` or `https://` and **must** be a valid address, otherwise it will give you an error.
Also, make sure that the address of **the script** is there, not the address of the actual login form. You can get this address by analyzing the login process with tools like Burpsuite etc., you know what I'm talking about...

### wordlist
**Usage:**
```sh
BP.py> set wordlist <path-to-wordlist>
```
wordlist parameter holds the local path to the wordlist that will be used in the attack. Wordlist **must** be in `.txt` format and every password must be on a new line, pretty much a standard wordlist format.

### username
**Usage:**
```sh
BP.py> set username <username>
```
username will be used as a username while brute-forcing and trying different passwords from the wordlist. Right now, the username stays the same during the whole brute-force process and this will not change very soon.

### error_identifier
**Usage:**
```sh
BP.py> set error_identifier <text>
```
error_identifier will be used when BruteProxy.py will be comparing the response from the server. It is necessary, because the BruteProxy.py can with this identify that the tried password was incorrect and can move to the next one. Basically, this is some keyword, that will be shown on the page if the wrong credentials were written. For example, if the wrong password message shown on the attacked page looks like this: `Oops! The password is incorrect! Try again...`, the error_identifier will be `incorrect` or just the whole message `Oops! The password is incorrect! Try again...` - just make sure that the error shown on page *does not* contain additional HTML code (like bold text) inside that message and if so, you can write HTML code in `error_identifier`, for example `Sorry! Password for user <strong>admin</strong> is incorrect...`.

### username_parameter
**Usage:**
```sh
BP.py> set username_paramater <text>
```
username_parameters holds the name of the parameter in GET/POST request which is transferring username. For example, if the requests parameters were `usrname=johnsmth&password=SecretPwd55`, the username_parameter would be set to `usrname`. By default, this is set to `username`.

### password_parameter
**Usage:**
```sh
BP.py> set password_paramater <text>
```
password_parameters holds the name of the parameter in GET/POST request which is transfering password. For example, if the requests parameters were `usrname=johnsmth&password=SecretPwd55`, the password_parameter would be set to `password`. By default, this is set to `password`.

### method
**Usage:**
```sh
BP.py> set method <post/get>
```
method is what method you want to use while sending requests to server. There are two available types, that are GET or POST. Default is `post`.

### Running attack
After we have set up all necessary parameters (we can make sure and review the parameters by typing `values` command in BruteProxy.py console), let's run the attack by typing:
```sh
BP.py> run
```
Then, we just have to wait. Keep on mind that attacking speed hardly depends on a lot of variables, for example, number of threads, fastness and response time of the victim server, fastness and response time of used proxies, etc.