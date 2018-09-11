Hyperdock supports external notifications sent by the _Supervisor_.

## Slack Notifications
To enable Slack notifications you need to create an "Slack app" in the API console as to get an authentication token. You can also use legacy tokens but these are not recommended by Slack, read more about Slack apps [here](https://api.slack.com/slack-apps).

Once you have an authenticated Slack app set the two following environment variables for the _Supervisor_:
- `SLACK_API_TOKEN`
- `SLACK_RECIPIENT` - The channel id/name or user id that shall receive the notifications.

## Pushover Notifications
To receive Pushover notifications you need to create a [Pushover](https://pushover.net/) account and install their app on your phone.

Then simply set these two environment variables for the _Supervisor_.
- `PUSHOVER_API_TOKEN`
- `PUSHOVER_USER_KEY` - The user or group to receive the notifications.