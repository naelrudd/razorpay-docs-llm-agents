> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Install the POS Gateway

> Install the Razorpay POS Gateway app and PAX USB driver on a Windows or Linux billing system for Wired POS integration.

Available in
🇮🇳 India

The POS Gateway app runs as a service on your billing system. It receives your [POS API](https://razorpay.com/docs/api/pos) requests at `http://localhost:8080` and sends the checkout to the POS device over USB. You need it for Wired integration only.

Send the `Authorization` header in every request to the POS Gateway, the same as for wireless requests. Know more about [authentication](https://razorpay.com/docs/api/pos#authentication).

> [tab] Windows
>
> **Requirements**
>
> * Windows 10 or later.
> * Administrator access.
> * A USB port for the POS device.
>
> ### Step 1: Get the Components
>
> Download these files from [Razorpay POS Bridge Releases](https://github.com/razorpay/razorpay-pos-bridge/releases) on GitHub:
>
> * **POS Gateway installer** for x64 systems (`razorpay-pos-gateway_windows_amd64.msi`).
> * **.NET SDK for POS** (`RazorpaySDK_NET6.zip`), only if your billing system is built on .NET.
>
> For these files, or if the link does not open, email [pos-support@razorpay.com](mailto:pos-support@razorpay.com) and ask for the POS Integrations team:
>
> * **PAX Windows USB driver** (zip file). Extract it.
> * **POS Gateway installer** for ARM64 systems (`razorpay-pos-gateway_windows_arm64.msi`).
> * **POS Gateway launcher** (optional), if you do not use the MSI installer. Extract it.
>
> ### Step 2: Install the PAX USB Driver
>
> 1. Go to the folder with the extracted USB driver.
> 2. Right-click `USBDriver.exe` and select **Run as administrator**.
> 3. If Windows Defender SmartScreen appears, click **Run anyway**.
> 4. In the PAX Drivers Installer window, click **One-Click Install**.
> 5. Click **Finish** when the installation completes.
>
> ### Step 3: Install the POS Gateway
>
> 1. Double-click the MSI file.
>
> 2. Choose the installation folder. The default is `C:\Program Files\razorpay-pos-gateway`.
>
> 3. Click **Next** and complete the installation.
>
> > [accordion] Install with the launcher instead
> >
> > 1. Go to the extracted launcher folder (`rzp-pos-gateway-<version>-windows`) and open the `bin` folder.
> > 2. Right-click `rzp-launcher` and select **Run as administrator**.
> > 3. Click **Yes** on the User Account Control prompt.
> > 4. If Windows Defender SmartScreen appears, click **Run anyway**.
>
> ### Step 4: Verify the Installation
>
> 1. Press **Win + R**, type `services.msc` and press **Enter**.
> 2. Find **Razorpay POS Gateway** in the list.
> 3. Check that the status is **Running**.

> [tab] Linux
>
> **Requirements**
>
> * A Linux distribution such as Ubuntu, Debian or CentOS.
> * `sudo` access.
> * A USB port for the POS device.
>
> ### Step 1: Get the Installer
>
> To get `razorpay-pos-gateway_linux_production.tar.gz`, email [pos-support@razorpay.com](mailto:pos-support@razorpay.com) and ask for the POS Integrations team.
>
> ### Step 2: Extract the Archive
>
> 1. Go to the folder with the file. For example:
>
>    ```bash theme={null}
>    cd ~/Downloads
>    ```
>
> 2. Extract the archive to the current folder:
>
>    ```bash theme={null}
>    tar -xzf razorpay-pos-gateway_linux_production.tar.gz
>    ```
>
>    Or extract it to a folder of your choice:
>
>    ```bash theme={null}
>    tar -xzf razorpay-pos-gateway_linux_production.tar.gz -C ~/my_install_dir
>    ```
>
> ### Step 3: Run the Installation Script
>
> 1. Go to the `scripts` folder inside the extracted `razorpay-pos-gateway` folder. For example, if you extracted the archive in `~/Downloads`:
>
>    ```bash theme={null}
>    cd ~/Downloads/razorpay-pos-gateway/scripts
>    ```
>
> 2. Run the script in one of these ways:
>
>    | Method | Command |
>    | - | - |
>    | Interactive | `sudo ./install.sh` |
>    | Non-interactive, default settings | `sudo ./install.sh --non-interactive` |
>    | Non-interactive, custom port | `sudo ./install.sh --port <CUSTOM_PORT> --non-interactive` |
>
> If you use a custom port, use it in place of `8080` in your API requests.
>
> ### Step 4: Manage the Service
>
> Use `systemctl` to manage the POS Gateway service:
>
> ```bash theme={null}
> # Start the service
> sudo systemctl start razorpay-pos-gateway
>
> # Stop the service
> sudo systemctl stop razorpay-pos-gateway
>
> # Restart the service
> sudo systemctl restart razorpay-pos-gateway
>
> # Check the status
> sudo systemctl status razorpay-pos-gateway
> ```

## Secure the Gateway

> [!WARNING]
>
> **Watch Out!**
>
> The POS Gateway listens on all network interfaces. Use a firewall to restrict ports `8080` and `8181` so that only your billing system can reach them.

## Check the Gateway

After installation, call the [health check endpoint](https://razorpay.com/docs/api/pos/gateway-health.md). The gateway is running if it returns `{"status": "ok"}`.

```bash theme={null}
curl http://localhost:8080/health
```

## Next Steps

[Set up the POS device](https://razorpay.com/docs/pos/billing-integration/set-up-device.md).
