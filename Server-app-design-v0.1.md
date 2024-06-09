Version 0.1 is the early prototype to check the interaction between components.

It works with a single sensor, and provides no user authorization - i.e. everyone has access to the state of a single sensor. No persistence layer is needed, sensor state is stored in-memory.

Notification is sent using Google Firebase Cloud Messaging. All users receive the notification non-selectively (FCM topic is used to broadcast).

Basic interaction may be shown in following diagram:

![interaction_0 1](https://github.com/kuzjka/lighthouse-community/assets/1489303/a3328a17-bda5-4bc7-b8ab-71245c228194)

Only FCM notifier implemetation is available in v0.1. In future versions more notifier implementations will be added (probably Дах service, Telegram bot)

### Software design

![AppDesign v0 1](https://github.com/kuzjka/lighthouse-community/assets/1489303/7e31a377-1a88-4605-8caa-60c6f9cddb68)


**SensorController** provides REST API endpoint for sensor device

**SensorService** stores the state of the sensor and last report timestamp. Also it has a method which execution is scheduled for regular execution. It checks the timestamp of last report from the sensor. If there were no reports for some time - 'power off' event is generated. If sensor state is 'off' and a new report is received - state is changed to 'on' and 'power on' event is generated.

**PowerEvent** - application event showing the change of sensor state. If `powerOn` attribute is `true` - sensor has just became active. If `powerOn` is `false` - the sensor has just lost power.

**NotificationManager** reacts to `PowerEvent` and calls registered notifiers to deliver the notification to end users. In v0.1 notifiers are predefined. In future versions notifiers will be selected based on the sensor which produced the event.

**Notifier** interface provides an abstraction of notification channel. v0.1 uses implementation, which notifies mobile app users via Firebase Cloud Messaging service. In future, more implementations may be added.
