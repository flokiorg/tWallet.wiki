This guide will walk you through the steps to configure and run tWallet.




- [Download and Installation](#download-and-installation): Guide to download and install tWallet
- [Configuration](#configuration): Instructions for configuring `twallet.conf`.
- [How to Run](#how-to-run): Starting your tWallet binary.
- [Security and recommendations](#security-and-recommendations): Security tips and best practices.
- [Support](#support)

---


## Download and installation
Download the latest wallet release:

- Go to the [releases](https://github.com/flokiorg/tWallet/releases/tag/0.1.0-alpha) page.

- Download the version suitable for your operating system and architecture.

tWallet is available on:

- Mac
- Linux
- Windows

### Install tWallet on Mac
#### **Mac with apple silicon**
Download [twallet-darwin-arm64-v0.1.0-alpha.tar.gz](https://github.com/flokiorg/tWallet/releases/download/0.1.0-alpha/twallet-darwin-arm64-v0.1.0-alpha.tar.gz) then extract the archive:

```bash
tar -xvf twallet-darwin-arm64-v0.1.0-alpha.tar.gz
```
#### **Mac with Intel chip**
Download [twallet-darwin-amd64-v0.1.0-alpha.tar.gz](https://github.com/flokiorg/tWallet/releases/download/0.1.0-alpha/twallet-darwin-amd64-v0.1.0-alpha.tar.gz) then extract the archive:

```bash
tar -xvf twallet-darwin-amd64-v0.1.0-alpha.tar.gz
```

💡 Ensure the binary is executable:
```bash
chmod +x twallet
```

&nbsp;



### Install tWallet on Linux
Download [twallet-linux-amd64-v0.1.0-alpha.tar.gz
](https://github.com/flokiorg/tWallet/releases/download/0.1.0-alpha/twallet-linux-amd64-v0.1.0-alpha.tar.gz) then extract the archive:

```bash
tar -xvf twallet-linux-amd64-v0.1.0-alpha.tar.gz
chmod +x twallet
```

#### **Install on Raspberry**
Download [twallet-linux-arm64-v0.1.0-alpha.tar.gz](https://github.com/flokiorg/tWallet/releases/download/0.1.0-alpha/twallet-linux-arm64-v0.1.0-alpha.tar.gz) then extract the archive:

```bash
tar -xvf twallet-linux-arm64-v0.1.0-alpha.tar.gz
chmod +x twallet
```


&nbsp;





### Install tWallet on Windows
Download [twallet-windows-amd64-v0.1.0-alpha.zip](https://github.com/flokiorg/tWallet/releases/download/0.1.0-alpha/twallet-windows-amd64-v0.1.0-alpha.zip) then extract the archive.



&nbsp;




## Configuration

Before using tWallet, you need to create a configuration file named `twallet.conf` in the same directory as tWallet binary. You can download a [sample config file](https://raw.githubusercontent.com/flokiorg/tWallet/refs/heads/main/sample-twallet.conf) from tWallet repository.

You need to update the Electrum server endpoint, which is used to interact with the Flokicoin network, including fetching balances, retrieving transaction history, and submitting transactions.

```ini
electserver = <your_electrum_server>:<port>
```
Find below a list of community-known Electrum servers:
| Author | Electrum Host | Port |
| --- | --- | ---  |
| myf | electrum.myfloki.com | 50001 |
| fpool | elect.fpool.net | 50001 |

Feel free to share your Electrum server with the community through [Discord](https://flokicoin.org/discord).

&nbsp;

## How to run

**On Mac and Linux/Raspberry:**
Navigate to the directory containing the extracted binary and run:

```bash
./twallet
```

💡 Authorize tWallet in System Settings and mark the developer as identified.

**On Windows:**
Navigate to the directory containing the extracted twallet.exe and double-click it or run it from the command line:
```bash
twallet.exe
```

💡 If Windows Defender or another antivirus blocks `twallet.exe`, you might need to explicitly allow or unblock it.


&nbsp;

## Security and Recommendations
- Never share your private keys or mnemonic phrases.
- Regularly update tWallet from the [releases page](https://github.com/flokiorg/tWallet/releases).

💡 **Tips**:
- When creating your mnemonic (seed phrase), it is strongly recommended to choose 24 words for increased security.
- Set a spending passphrase to authorize transactions securely.


&nbsp;

## Support
For further assistance, join the `#tWallet` channel in the [Flokicoin Discord Community](https://flokicoin.org/discord).