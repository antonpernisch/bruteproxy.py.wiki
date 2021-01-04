### Objectives for this page
* Explain what this feature is
* Explain how to properly set up this feature
* Explain how to choose the correct number of threads without over-flooding the server

### What is multi-threading?
If the requesting thread that is sending the requests to the server is only one, it would take a very long time to complete a large wordlist, since the attempts/sec is very low. That is why every good brute-forcer should have multi-threading. Basically, multiple threads (in some cases, even hundreds of them) are working together, sharing information with each other and thus speeding up the process significantly. In the sake of protecting your machine from lags, or even crash, currently, the maximum number of threads in BruteProxy is 100, but for those who know what they are doing, you can edit the maximum threads by changing the value of variable on line 134 in main, BruteProxy.py file.

### Setting up multi-threading
So fire up the BruteProxy console and make sure that the version of your BruteProxy is b1.2.1dev or newer. By typing
```sh
BP.py> values
```
you can see that by default, BruteProxy will run on four threads. This number is fine, but in case you want to speed up the process, you can edit the number of threads by the `threads` command, which has the following syntax: `threads <number-of-threads>`. So, for example, let's say that I want 20 threads in my attack. I will set up it like this:
```sh
BP.py> threads 20
```

You have just successfully changed the number of attacking threads!

### Choosing the correct number
Now, how many threads you should use? You must keep in mind that if you set the threads to default maximum (which is 100) and will attack weak server, the server will be over-flooded, response time will slow down to even tens of seconds or even will crash the server in some cases (as I have crashed my testing server...).

Fine-tuning the number of threads is basically a try-and-fail method. Setup the number of you choice, for example 50, by typing
```sh
BP.py> threads 50
```
and keep an eye on the rising number that is showing the current attempt number.
If this number is increasing fast and is stable (without any interruptions and stops), that means the server is taking the attack and we can increase the threads! Press Ctrl+C to stop the attack and wait till all threads terminate. Then you can increase the number of threads, for example by 20, buy typing
```sh
BP.py> threads 70
```
and `run` again. Then watch the number again. When you will see that the number is increasing slowly, or is unstable (meaning that for some time it is climbing, then stops for a couple of seconds and then again starts climbing, etc., etc.), that usually means that server is not keeping with our demand and we are sending too many requests. End the attack by pressing Ctrl+C and decrease the number.

And just like so, you can fine-tune the threads while keeping other settings the same. Just make sure you press Ctrl+C only in attack mode, otherwise, you will quit the whole console.