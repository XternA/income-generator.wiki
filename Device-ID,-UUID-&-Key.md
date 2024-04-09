## Device ID (UUID)

Applications that require device ID when registering in the dashboard can be found during the setup configuration phase when auto-generating a UUID for the first time.

```markdown
[ EARNAPP ]
Go to https://bit.ly/4a4XJLF to register account. (CTRL + Click)
 - If previously installed. Obtain UUID from the dashboard to re-assign. Recommended, otherwise new UUID is generated. Go to dashboard to register device.
Do you want to auto-generate a new UUID for EARNAPP_DEVICE_UUID? (y/n): y
A new UUID has been auto-generated for EARNAPP_DEVICE_UUID: sdk-node-ae2c09e9196741bcf251e8524975ef90

Press Enter to continue...
```
Note this ID and register it in the dashboard when needed.

Alternatively, this ID is also stored in the `.env` configuration file.

### UUID Re-Use
In the event, the UUID is needed again for re-registering the same machine. Obtain the UUID from the application site's dashboard, typically in the device section.

This UUID can then be re-applied when configuring the app's credentials in the tool's setup configurations.
```
[ EARNAPP ]
Go to https://bit.ly/4a4XJLF to register account. (CTRL + Click)
 - If previously installed. Obtain UUID from the dashboard to re-assign. Recommended, otherwise new UUID is generated. Go to dashboard to register device.
Do you want to auto-generate a new UUID for EARNAPP_DEVICE_UUID? (y/n): n
Do you want to define an existing UUID? (y/n): y
Enter a new value for EARNAPP_DEVICE_UUID (or press Enter to skip): sdk-node-ae2c09e9196741bcf251e8524975ef90
```
This is so that the same device continues to be registered in the application's dashboard, instead of duplicate entries. This is important as some apps don't permit deleting/modifying once a device is added so you might run out of limits or have many orphan devices shown in the dashboard.