> ℹ️  It is strongly recommended to exit the tool after updating and launching it again for changes to fully apply.

The tool is capable of performing an update in sync with this project repository when you select the `Check and get update` option.

Your pre-configured configuration file is never overwritten as this is automatically created the first time if it doesn't exist and is always stored locally within the tool's folder parent directory.

```markdown
Income Generator Application Manager
----------------------------------------

1. Backup & restore config
2. Manage application state
3. Reset resource limit
4. Reset all back to default
5. Check and get update
0. Return to Main Menu

Select an option (1-5):
```

⚠️ It is always recommended to re-run the `Setup configuration` option to update and configure any new applications that may be added to the stack.

There are two ways to achieve this:
* Run option `Setup Configuration` - Preserves resource limit set and existing app credential configs.
* Run option `Reset all back to default` - Will reset everything including resource limits and all app credentials previously set will be cleared.

***
The `.env` file is where the underlying configurations are stored.