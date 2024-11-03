Once the tool has been registered, it can be executed and run from anywhere thin the command line.

Just simply type `igm` and execute.

```markdown
Income Generator Application Manager
----------------------------------------

Hostname:         Server
Platform:         Linux
Architecture:     arm64v8 (aarch64)

Limit Type Applied:       BASE
Number of CPU Cores:      4
Total RAM:                23981 MB
Calculated CPU Limit:     0.2
Calculated RAM Limit:     320 MB
Calculated Reservation:   160 MB
----------------------------------------

1. Install & Run Applications
2. Setup Configuration
3. Start Applications
4. Stop Applications
5. Remove Applications
6. Show Installed Applications
7. Manage Docker
8. Change Resource Limits
9. Manage Tool
0. Quit

Select an option (1-9):
```

You will get a UI interface that is simple and easy to use. 

Be it setting up the credentials for the applications, installing Docker or managing the deployed applications, it can be done all within the tool. This makes it easy to deploy on multiple machines and easily manage it.

## First Time Use
When the tool is run for the very first time, a configuration file `.env` will be created dynamically. Again if settings are reset back to default. The configuration will contain the hostname of the system shown on the UI. This will be used as the device name when registering as the alias.

You will need to run the `Setup Configuration` option to set the credentials for each of the applications before running the `Install & Run Applications` option as they will be applied directly to the applications.

All secrets are stored locally within the `.env` file.

> If you only want to setup for certain applications and avoid setting up for other apps, see [Enable & Disable Applications](Enable-And-Disable-Applications). However you will still need to go through the setup again if you decided to enable certain applications that hasn't been configured, so it's best to setup now first.

## Configurations
For example, you can also register the accounts from the tool itself. It will direct you to the browser to register the account along with some tips that you are required to do to register the device onto the account.

```markdown
[ EARNAPP ]
Go to https://bit.ly/4a4XJLF to register account. (CTRL + Click)
 - If previously installed. Obtain UUID from the dashboard to re-assign. Recommended, otherwise new UUID is generated. Go to dashboard to register device.

Do you want to auto-generate a new UUID for EARNAPP_DEVICE_UUID? (y/n):
```

