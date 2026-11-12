<a id="telegram"></a>

<a id="pre-requisites"></a>

### Pre-requisites

In order to configure Semaphore EX to send alerts via Telegram, a few steps are required beforehand on the Telegram side.  You'll need to create your own bot that will receive the webhook and you'll need to know the ID of the chat you want to send the message to.

<a id="bot-setup"></a>

#### Bot setup

The easiest way to set up your own bot is to use @BotFather.

1. In your Telegram client, message @BotFather with `/start`.
1. Follow the prompts to create a new bot and take note of the Authorization Token given in the last step.  Note: this token is secret and should be treated as such.
1. Message your new bot with `/start` to start the bot so it can receive messages.

<a id="chat-id"></a>

#### Chat ID

1. In your Telegram client, message @RawDataBot with any message.
1.  Copy the value for the `id` key in the `chat` map.

<a id="testing"></a>

#### Testing

You can use cURL to validate your settings above as follows:

```
curl -X POST https://api.telegram.org/botYOUR_BOT_TOKEN/sendMessage \
  -d chat_id=YOUR_CHAT_ID \
  -d text="Test message from curl"
```

<a id="configuration"></a>

### Configuration

Using the Chat ID and Token from the previous steps, you can now configure Semaphore EX to send Telegram Alerts as follows:

```
telegram_alert: True
telegram_chat: <chat id>
telegram_token: <token>
```

`config.json` example:

```json
{
    "telegram_alert": true,
    "telegram_token": "64********:AAG****_rM6obyR********************",
    "telegram_chat":  ""
}
```

<a id="per-project-chat-ids"></a>

### Per-project Chat IDs

Each project can use a unique Chat ID.  This allows you to separate notifications by project rather than have them all go to the same chat. This overrides the global Chat ID from above.

### Task messages

The default message shows the template name, task ID, result and author. It includes the version and description when available. The task ID links to the task when `web_host` provides an absolute HTTP or HTTPS URL. Otherwise, Telegram receives the task ID as plain text. For scheduled tasks, the author includes the schedule name when available and falls back to `schedule` when the schedule cannot be found.
