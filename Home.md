# Welcome to the TBotSmasher wiki!

Hi everyone, just some information on how to use this tool. This is a very initial version which can be used to send strings/payloads to a Telegram Bot. 

This tool uses your own Telegram identity to run the tests, so before use it make sure you get your api_id and api_hash as described on Telegram documentation:

https://core.telegram.org/api/obtaining_api_id

In order to run the tool, you will need to install telethon library using pip:

`python3 -m pip install --upgrade telethon`

Once you have telethon installed, api_id and api_hash you would need to export two variables:

`export API_ID="your api_id here"`
`export API_HASH="your api_hash here"`

Now you are ready to run it:


`python3 TBotSmasher.py -p "STRING YOU WANT TO SEND" -c "COMMAND IF ANY" -t 5 -b BOTHANDLE`


-t  => It is the time the script will wait for potential response from the chat after sending the payload.

-p  => The payload or string you want to send to the Telegram bot.

-c  => Command, it will be used to compose the string sent to the bot.

-b  => The bot's identification on Telegram without the @

You can use a Telegram client to actually watch what is happening and debug it if needed. You will be prompted to enter your phone to confirm the 2FA like:

`Please enter your phone (or bot token): +COUNTRYPHONE`

`Please enter the code you received: ?????`

`Signed in successfully as YOURNAME`

We **are not responsible for the usage of this tool**, use it at your own risk. Your account can be blocked/banned from Telegram forever if you don't play by the rules !







