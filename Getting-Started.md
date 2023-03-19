Download the latest release from the repository and add it to your project.

Open the file and change the config to your needs.

You should have a server or web-location where a json file is stored with your server version.
The inside of the json file should look like this:

`{"version":"1.0"}`

Now place a direct link to the location of this json in the config of the library.

You need to specify a local app version. You can manually change the value in the library every time or if you have a global variable in your project with the app version you can specify that here too. Just make sure it is in string format and looks the same as the server version.

We now have one more thing to do.
To start checking. place `bpVersionChecker.check()` somewhere in your code (preferably in your initialization) and let it do its job! Make sure to add the script to your html file!

You will receive the states in the browser console, but to make use of them (e.g. display a message on screen if a update is available) you need to process the return values of this library. Read how to do that [here](https://github.com/BeldrDev/bpVersionChecker/wiki/Return-values-&-handeling-states).



Written by @beldrdev (version 0.1)