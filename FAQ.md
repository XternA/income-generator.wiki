## How Does it Work?
The tool runs a series of applications in a stack in a containerized environment isolated from the host to generate passive income. By essentially selling your internet bandwidth which you have already paid and never utilised 100%, it can be monetized to earn back some of the expenses.

## What Information Is Required?
* The only information that is required for registration is usually just the email and password.
* When configuring the email, password or API keys are required. This is stored and configured locally.
* For payout withdrawal, the required information can be of your choice depending on the platform's supported withdrawal method. This is usually PayPal, WebMoney, Payeer, and Cryptocurrencies.

## Is It Safe?
* Your credentials, API keys etc used to load the applications are all stored locally within the tool folder in a `.env` file. This information is only available to you when you run the setup configuration to configure the applications. The file is dynamically generated when the tool runs and no file exists. It also doesn't get replaced when performing an update to the latest tool version.
* All of the applications are run within a containerized docker environment called containers which is isolated from the host system, increasing security and privacy.
