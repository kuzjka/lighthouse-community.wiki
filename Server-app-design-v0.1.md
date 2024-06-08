Version 0.1 is the early prototype to check the interaction between components.

It works with a single sensor, and provides no user authorization - i.e. everyone has access to the state of a single sensor. No persistence layer is needed, sensor state is stored in-memory.

Notification is sent using Google Firebase Cloud Messaging. All users receive the notification non-selectively (FCM topic is used to broadcast).

![interaction_0 1](https://github.com/kuzjka/lighthouse-community/assets/1489303/a3328a17-bda5-4bc7-b8ab-71245c228194)

Only FCM notifier implemetation is available in v0.1. In future versions more notifier implementations will be added (probably Дах service, Telegram bot)