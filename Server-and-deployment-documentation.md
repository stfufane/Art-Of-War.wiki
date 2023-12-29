# Multiplayer on the web

This game is mostly a learning experience for the Godot engine, I started by just implementing multiplayer on a local network but thought it would be fun to make it available online and see what potential obstacles I'd meet along the way. 

⚠️ It's my personal experience, it does not mean it's the best way to do it, I'll welcome any opinions on ways to approach this better :)

It works anyway, so here is what I did so far.

## Setup the dedicated server

First things first, we need a server :) I have no budget for this, so I turned to Oracle Cloud since they offer a free dedicated server. ([check here](https://www.oracle.com/fr/cloud/free/)). I won't go too much into details about this step, there are some articles that will explain better than me how to setup an instance, it's pretty straight-forward. Just so you know, I chose a Ubuntu 22.04 distribution. Of course you need a SSH key to connect to it. The only specific thing to know for our setup is that some network rules must be set to authorize incoming traffic on our game port. 

To do this, you need to navigate to `Networking -> Virtual cloud networks -> [My VCN] -> Security List Details` and add new ingress rules. I added 2 rules because my game port is in this range and I'll also have a server running (I'll come back to that later) : 

![image](https://github.com/stfufane/Art-Of-War/assets/20049886/19844f3d-e5fe-4992-9099-2f60bfb70e47)

The second rule is the same but with TCP instead of UDP.

## Deploy the game

Once the server is setup and you can access it with SSH, time to test the game server there. 

First, if you never exported your game, you need to download the export templates for your current version of Godot. To do this go to `Editor -> Manage Export Templates...` and just click the `Download and Install` button. Once it's done, you can finally open the `Project -> Export` menu.

To add a new configuration, click the `Add...` button at the top and select `Linux/X11`. In the first tab, I chose `Embed PCK` to have just one file and left the other options to their default value. In the Resources tab, you need to choose the `Export as dedicated server` export mode so it will only export the bare minimum to run the game in headless mode.

All done, you can export the project. Export as a zip instead of x86_64, the compression is quite effective for the size of the export.

![image](https://github.com/stfufane/Art-Of-War/assets/20049886/d622858a-3c8f-4adf-a343-e7ae41188557)

Now you're ready to send your game to the server, for that just type `scp MyExport.zip ubuntu@my.server.ip:/home/ubuntu/` 

Now connect via ssh to your server, put your game export wherever you want and just do this : 
```bash
cd my-game
unzip my-game.zip
sh my-game.sh --headless # headless option is important so the game knows it need no graphics or audio
```

You should see your game server starting and waiting, it means everything is running smoothly so far, great :) You can try to debug your client and see if it connects correctly. Just change `localhost` to your server IP, and the port should be in the range you authorized when setting up the server.

If it does not work at this point, you'll probably have to fiddle with the network rules, it's no fun and I'm no expert in that field, sorry 😬 

## Auto-deploy the game from github webhooks

I have a quite poor internet connection, living in the countryside, and upload is really terrible, so I thought it would be nice to use the power of github webhooks to automatically deploy my game server and not rely on export/upload every time. So I created a webhook : 

![image](https://github.com/stfufane/Art-Of-War/assets/20049886/572f9960-cb0b-452e-a909-092374e6a403)

And server side, I setup [Deno](https://deno.com/) and added a script in `/home/ubuntu/Deno` with [this code](https://gist.github.com/stfufane/de67664b28f3a4a39a1366e97ff8924d) and a `.env` file with this content : 

```.env
GITHUB_WEBHOOK_SECRET=verytopsecretstuff
PORT=1234
```

⚠️ The port here must fit in the range that was setup in the server rules at the beginning.

I then created a service `webhook.service` in `/etc/systemd/system` with these settings 

```ini
[Unit]
Description=Github Webhook Server
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/Deno
ExecStart=/home/ubuntu/.deno/bin/deno run -A /home/ubuntu/Deno/webhook.ts

Restart=on-failure

[Install]
WantedBy=default.target
```

I then activated it : 

```bash
sudo chmod 664 webhook.service
sudo systemctl daemon-reload
sudo systemctl enable webhook.service
sudo systemctl start webhook
# Check that it started
sudo systemctl status webhook
```

Now every time I push on github, the server will catch it and do something. Now let's see what we can do with that !

## Export the game from inside the server 

Ok so now we're notified every time there's a push on the repository. First thing to do is have a local clone to be able to pull the last changes. I'll keep things simple for now and work with just one branch, but it would be possible to parse the webhook to get the branch that was pushed and do it dynamically. Anyway, let's clone our game in `/home/ubuntu/my-game/repository` 

### Enable headless export

If you have run the game server at least once, a folder has been created in `/home/ubuntu/.local/share/godot`, if not, let's create it. To be able to export directly from here, we must install Godot and the export templates like we did on the Godot GUI. Unfortunately we don't have a GUI here so we need to do it manually. To do that, go to the downloads page for Linux on https://godotengine.org/download/linux/ and find the All Downloads block.

![image](https://github.com/stfufane/Art-Of-War/assets/20049886/44c03ebc-f272-444b-8f83-241a9a5f5a54)

Don't download the files but retrieve the links for `Linux - Standard (x86_64)` and `Export templates`. Then on the server, just use `wget` with the URLs you just copied. 

Put the Godot executable in `/home/ubuntu/Godot` and the export templates in `/home/ubuntu/.local/share/godot/export_templates`.

Here, create a folder with the name of the version of Godot you're using (`4.2.1.stable` for example), copy the .tpz file inside and unzip it.

Now you should be able to launch this command from the godot folder : 

```bash
# --headless because we have no GUI
# --path to tell where the project.godot file is
# --export-debug to define the name of the export configuration we want to use (Linux/X11 is the default but you can name it as you want)
# the last parameter is the name of executable that will be created with the full path. Relative paths work too btw
./Godot_v4.2.1-stable_linux.x86_64 --headless --verbose --path /home/ubuntu/my-game/repository --export-debug "Linux/X11" /home/ubuntu/my-game/mygame 
``` 

Good job, you now have exported your game from source :)

### Create a service to run the game server

Like the web server before, we can create a service that will run automatically, and that can be restarted at will.

Follow the same steps as before but call your service `mygame.service` and put the following content inside : 
```ini
[Unit]
Description=My Game Server
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/my-game
ExecStart=sh mygame.sh --headless

Restart=on-failure

[Install]
WantedBy=default.target
```

Now if you start your service, it should work the same way as in the first steps when we ran it manually. You can start/stop/restart it and check the logs with `journalctl`.

### The webhook script

Okay, last thing now, we told the webhook server to do something when it receives a push, but did not define that something. Now you just need to add an `action.sh` where you have your `webhook.ts` file and put this inside : 

```bash
echo "Handle webhook"
# Go to the repository and pull the last changes
cd /home/ubuntu/my-game/repository
git pull
# Stop the service before replacing the files
sudo systemctl stop mygame
sleep 2
cd /home/ubuntu/Godot
# Clean the old executable
rm /home/ubuntu/my-game/mygame
# Use the same export method we used before
./Godot_v4.2.1-stable_linux.x86_64 --headless --verbose --path /home/ubuntu/my-game/repository --export-debug "Linux/X11" /home/ubuntu/my-game/mygame sleep 2
# Restart the service
sudo systemctl start mygame
echo "Done handling the webhook"
```

After all that, you're good to go. 

## Conclusion

It took me a couple evenings to get all that setup but it's worth it, it simplifies deployment a lot and shows that having Godot multiplayer over the internet is not too complicated. Of course here it uses a very basic server, it's ok for testing purposes, but most of the manipulations shown here would be the same on a bigger server and cover most of the needs for a solo developer.

Enjoy and don't hesitate if you have any questions or feedbacks !