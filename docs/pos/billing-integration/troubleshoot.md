> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Troubleshoot the Integration

> Fix common Razorpay POS Gateway and device issues, check the connected device, find log and configuration files and contact support.

Available in
🇮🇳 India

Use this page to fix common issues with the POS Gateway and the POS device. For API errors, refer to [POS API Errors](https://razorpay.com/docs/api/pos/errors.md).

## Check the Gateway

Call the [health check endpoint](https://razorpay.com/docs/api/pos/gateway-health.md). The gateway is running if it returns `{"status": "ok"}`.

```bash theme={null}
curl http://localhost:8080/health
```

## Check the Connected Device

For Wired integration, call `GET /v1/pos/terminals` to see the device connected to the POS Gateway over USB.

```bash theme={null}
curl http://localhost:8080/v1/pos/terminals
```

```json theme={null}
{
  "success": true,
  "data": [
    {
      "connected": true,
      "state": "COMMAND",
      "port": "COM3",
      "last_seen": "2026-12-02T14:05:31+05:30"
    }
  ]
}
```

| `state` | Meaning |
| - | - |
| `COMMAND` | The device is connected and ready for a checkout. |
| `DISCONNECTED` | The device is not connected. Check the USB cable and the device. |
| `PROXY` | The device is connected in proxy mode. |

## Common Issues

> [tab] Windows
>
> | Issue | Solution |
> | - | - |
> | The service does not start. | 1. Open **Services** (`services.msc`).  2. Find **Razorpay POS Gateway**.  3. Right-click it and select **Restart**. |
> | The port is already in use. | 1. Stop the service that uses the port.  2. Or set a different port in the `app.toml` configuration file.  3. Restart the Razorpay POS Gateway service. |
> | The device does not respond. | 1. On the PAX device, go to **Settings**, enter the password and open **Apps**.  2. Find the Razorpay POS app.  3. Clear the app data.  4. Open the Razorpay POS app and allow all permissions.  5. Log in again.  6. Restart the Razorpay POS Gateway service. |

> [tab] Linux
>
> | Issue | Solution |
> | - | - |
> | Permission denied during installation. | Run the installation commands with `sudo`. |
> | The service does not start. | Restart the service and check its status:  `sudo systemctl restart razorpay-pos-gateway`  `sudo systemctl status razorpay-pos-gateway` |

> [tab] Device
>
> | Issue | Solution |
> | - | - |
> | The Razorpay POS app does not open. | 1. Force stop the Razorpay POS app.  2. Clear the app data.  3. Open the app and log in again. |

## Log Files

| System | Location |
| - | - |
| Windows | `C:\Program Files\razorpay-pos-gateway\logs\service.log` |
| Linux | `<INSTALL_DIR>/razorpay-pos-gateway/logs/service.log` |

## Configuration File

| System | Location |
| - | - |
| Windows | `C:\Program Files\razorpay-pos-gateway\config\app.toml` |
| Linux | `<INSTALL_DIR>/razorpay-pos-gateway/config/app.toml` |

Sample configuration:

```toml theme={null}
[server]
host = "0.0.0.0"
port = 8080
max_body_size = 10485760
rate_limit_rps = 100

[server.timeouts]
read_timeout = "30s"
write_timeout = "30s"
idle_timeout = "120s"
```

By default, the gateway accepts up to 100 requests per second (`rate_limit_rps`) and request bodies up to 10 MB (`max_body_size`).

> [!WARNING]
>
> **Watch Out!**
>
> With `host = "0.0.0.0"`, the gateway listens on all network interfaces. Use a firewall to restrict ports `8080` and `8181` so that only your billing system can reach them.

Back up the configuration file before you update the POS Gateway.

## Best Practices

* **Security**: Store API keys securely and never share them. Restrict the gateway ports with a firewall. Update the POS Gateway regularly.
* **Testing**: Test with small amounts first. Test successful payments, failed payments and network interruptions.
* **Monitoring**: Check the service status and the log files regularly. Set up alerts for service failures.
* **Maintenance**: Keep the device firmware updated. Clear the app cache if you see issues.
* **Connectivity**: Keep the device connected to the internet for Wireless integration.

## Contact Support

If the issue continues, [raise a request with Razorpay POS support](https://razorpay.com/docs/pos/dashboard/support.md) and share:

* Screenshots of the error.
* Log files from the `logs` folder.
* The device serial number.
* The order ID, if available.
* The API request and response.
