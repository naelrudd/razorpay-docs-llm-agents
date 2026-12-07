> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Check POS Gateway Health

> Check that the Razorpay POS Gateway app is running on your billing system before you send payments to a wired POS device.

Available in
🇮🇳 India

Use this endpoint to check that the POS Gateway app is running on your billing system. This endpoint applies to Wired integration only.

If the request fails, [restart the POS Gateway service](https://razorpay.com/docs/pos/billing-integration/troubleshoot.md).

```bash Curl theme={null}
curl -X GET http://localhost:8080/health
```

```json Success theme={null}
{
  "status": "ok"
}
```

## Response Parameters

**status** `string`

Status of the POS Gateway app. `ok` means the gateway is running.
