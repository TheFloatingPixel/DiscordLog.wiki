This page shows the setup process for DiscordLog. 

## Plugin Setup

Download the latest release from [here](https://github.com/TheFloatingPixel/DiscordLog/releases), and copy the .jar file into the plugins folder.
   
Run the server to create the configuration file. Try running the command `/discordlog info`. 
You should see a message similar to this

![obraz](https://user-images.githubusercontent.com/110129491/192120567-07eb41ff-997d-4913-8b31-4f980cc0f2d8.png)


## Discord Webhook Setup

1. Open Discord and go to the channel that you want to log the events to. 

2. Open the channels settings and go to integrations.

3. Press `Create Webhook`, and give a name to it.

![obraz](https://user-images.githubusercontent.com/110129491/192121028-380729ae-58d9-49e6-b010-a1ed9c18339f.png)

4. Copy the webhook URL, and paste it under the `webhooks` section in the configuration.

   Your config file should now look something like this
   
   ```yml
   webhooks:
     - https://discord.com/api/webhooks/id/token

   # ...
   ```

Now run `/discordlog reload-config` and `/discordlog test-webhooks`. If everything worked, you should see a test message in your discord channel.

![obraz](https://user-images.githubusercontent.com/110129491/192120782-24be39b9-fd25-4ab0-92e1-ee9ce0150c80.png)

![obraz](https://user-images.githubusercontent.com/110129491/192120751-d9771c73-2700-4ca2-bec0-8e4de5c28c14.png)

## Conclusion

Hooray! You just set up DiscordLog! You can further customize it by following the instructions [here](https://github.com/TheFloatingPixel/DiscordLog/wiki/Customization).