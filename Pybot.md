To use the discord bot, you need to set up a discord application bot:

- Make a new app on discord developer portal.

In the bot panel, you need to hit the reset token button and copy the token code it gives you:
![image](https://github.com/CoffeeVampir3/manual1111/assets/48565901/79723344-c9be-4c9d-9e4e-63922370878c)

Copy and paste the token code into a new file called token.txt in the same folder as pybot.py


Click on the url generator under Oath2:
![image](https://github.com/CoffeeVampir3/manual1111/assets/48565901/d0261224-9df3-4223-8521-79eea4297978)

Set the neccesary scope, this is a bot that uses application commands so at least:
![image](https://github.com/CoffeeVampir3/manual1111/assets/48565901/adee3c1d-1d5f-4dbb-9b98-289827adb8d2)

Set the bot's permissions, these are the minimum you'll need:

![image](https://github.com/CoffeeVampir3/manual1111/assets/48565901/392c3e89-6c98-47a5-b750-fd0447332ee4)

You can now use the generated url at the bottom of the page to invite the bot to your discord server. 

Run the bot by calling `python pybot.py modelpath` for example:
`python pybot.py models/sd_xl_base_1.0_0.9vae.safetensors`

After a minute or so if there's no errors, the bot should connect, if you type `/generate` you should see the bot's command pop up in the discord window.