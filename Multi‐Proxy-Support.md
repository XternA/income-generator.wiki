> Work in progress 👷🏻

```markdown
Income Generator Proxy Manager
----------------------------------------

Available Proxies: 6

1. Setup Proxies
2. Select Applications
3. Install Proxy Applications
4. Remove Proxy Applications
5. Show Installed Applications
6. View Proxies
7. Reset Proxies
0. Quit

Select an option (1-7): 
```

Multi-Proxy is supported, via a list of defined proxy entries, easily scale up and create multiple instances using Income Generator's proxy menu without requiring additional setup or reconfiguration.

This allows you to deploy proxy applications alongside standard non-proxy instances whilst using the same setup file.

IGM's proxy menu is accessed separately from IGM via:

```
igm proxy
```
CLI commands for proxy operation is also available. See `igm help` for a list of commands.

Proxy entries must be defined with the following schema format:

- With Authentication
  - protocol://username:password@proxy_url:proxy_port
- Without Authentication
  - protocol://proxy_url:proxy_port
