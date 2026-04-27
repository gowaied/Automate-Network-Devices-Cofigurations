A Python-based automation script utilizing the **Netmiko** library to perform bulk configuration of Cisco IOS switches and routers. This script automates the creation of Loopback interfaces, user management, and OSPF routing configuration with built-in input validation and error handling.

## 🌟 Features

- **Multi-Device Support:** Simultaneously manages switches and routers through organized data structures.
- **Dynamic OSPF Configuration:** Automatically maps specific network advertisements to the correct routers using a lookup dictionary.
- **Input Validation:** Uses the `ipaddress` library to ensure Loopback IPs are valid before attempting configuration.
- **Robust Error Handling:** Catches `Authentication` and `Timeout` exceptions to prevent script crashes during large deployments.
- **Optimized Execution:** Bundles commands into sets to minimize SSH session overhead and configuration mode transitions.


## 🚀 How It Works

- **Credentials:** The script securely prompts for the SSH password and Enable secret using getpass.

- **Switch Logic:** - Connects to defined switches.

      - Prompts for a Loopback IP/Mask.

      - Configures a management user and the Loopback interface.

    Router Logic:

      - Connects to defined routers.

      - Configures the Loopback interface.

      - Automatically pulls the correct OSPF network list for that specific router.

      - Configures OSPF Process 1 and sets the Loopback as a passive interface.

## Safety & Best Practices

- **Security:** No plain-text passwords are stored in the script.

- **Config Archival:** The script automatically runs write memory (save config) after successful changes.

- **Verification:** Includes a show ip interface brief check for switches to verify the new Loopback state.


## 🛠️ Requirements

- Python 3.x
- `netmiko` library
- `getpass` (built-in)
- `ipaddress` (built-in)

To install the required library:
```bash
pip install netmiko
