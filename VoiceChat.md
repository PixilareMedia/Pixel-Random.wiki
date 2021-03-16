# Voice Chat Server Setup NO Dedicated IP

If you do not have a Dedicated IP for your server were going to tell you how to setup the in-game voicechat mod.

If you have a dedicated IP please follow [This Guide](https://modrepo.de/minecraft/voicechat/wiki/?t=setup)

***

## Step 1

Well if you don't have a dedicated IP were asuming that your on a shared hosted box from someone like MCProHosting, PebbleHost or someone of the likes. You need to find out if your Host allows you to add additional ports to the server that you are using. Once you've figured that out continue reading

## Step 2

Navigate to where you add more ports to your server and add 1 additional port, and take note of what that port is. (ex "25566")

## Step 3

Download the update to the server and power cycle the server (Turn the server on & off once its done loading).

## Step 4

Open the **world folder** and navigate to the **serverconfig** sub-folder, the find the file called **voicechat-server.toml** and open it.

(/"world name"/serverconfig/voicechat-server.toml)

## Step 5

Find the option called port (it will most likely be on line 5) and input the port that you obtained in Step 2 (ex "port = 25566"). Also feel free to change any of the other setting in there to best suit your server.

## Step 6

Turn on your server and have yourself and a friend login and test it.