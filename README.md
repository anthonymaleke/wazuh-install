<p align="center">
<img src="https://i.imgur.com/m0AfMLb.png" alt="Wazuh logo"/>
</p>

# wazuh-install

Part 2 of 3 in the Wazuh SIEM Lab on Azure. This repository installs the three Wazuh central components on one host with the official installation assistant, then verifies that everything is running.

Video walkthrough: [Full lab on YouTube](https://youtu.be/Sv7vw-rw3vo)

Previous part: `wazuh-azure-prereqs`
Next part: `wazuh-agent-detection`

## Components installed

| Component | Role |
| --------- | ---- |
| Wazuh indexer | Stores and indexes alerts |
| Wazuh server (manager) | Analyzes data from agents and generates alerts |
| Wazuh dashboard | Web interface for searching and visualizing alerts |

The installer also sets up Filebeat, which ships alerts from the server to the indexer.

## Steps performed

1. Connected to `vm-wazuh-server` over SSH.
2. Ran the installation assistant in all-in-one mode (from the official quickstart):

   ```
   curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
   ```

3. Saved the generated `admin` credentials to a private password manager. All generated passwords are also stored in `wazuh-install-files.tar`:

   ```
   sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
   ```

4. Opened `https://<SERVER_PUBLIC_IP>` and accepted the self-signed certificate warning, which is expected with the default certificate.
5. Logged in as `admin`.
6. Verified the services and recorded the installed version.
7. Disabled the Wazuh package repository so a routine `apt upgrade` cannot break the deployment, as the Wazuh docs recommend.

## Verification

```
sudo systemctl is-active wazuh-indexer wazuh-manager filebeat wazuh-dashboard
sudo /var/ossec/bin/wazuh-control info
```

- [x] All four services report `active`
- [x] `wazuh-control info` shows the installed `WAZUH_VERSION`
- [x] Dashboard loads over HTTPS and the `admin` login works

The installed manager version matters for the next part: the agent version must be the same as or older than the manager.

## Troubleshooting

| Symptom | Check |
| ------- | ----- |
| Dashboard does not load | `sudo ss -tlnp \| grep 443`, `sudo journalctl -u wazuh-dashboard`, and confirm the NSG rule uses the current public IP |
| Installer failed | `sudo tail -100 /var/log/wazuh-install.log` |
| Certificate or timestamp errors | Check clock sync with `timedatectl` |
| Start over | `sudo bash ./wazuh-install.sh --uninstall` |

## Security notes

- `wazuh-install-files.tar` contains credentials and certificates and is never committed.
- The dashboard is reachable only from my public IP through the NSG.

## Reference

https://documentation.wazuh.com/current/quickstart.html
