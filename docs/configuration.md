> **Rendered documentation:** [docs.utpro.dev](https://docs.utpro.dev/uTPro.Feature.MailHub/) is the canonical, always-current home of this page.

# Configuration Guide

uTPro Mail Hub provides options to control tracking behavior, sensitive data persistence, and retention lifetimes.

---

## AppSettings Schema

Configure options under the `uTPro:MailHub` key in `appsettings.json`:

```json
{
  "uTPro": {
    "MailHub": {
      "Mode": "Log",
      "StoreBody": true,
      "RetentionDays": 30,
      "MaxRetry": 3,
      "RetryDelaySeconds": 60,
      "ProcessIntervalSeconds": 30,
      "ProcessingTimeoutSeconds": 300
    }
  }
}
```

---

## Settings Reference

### `Mode`
- **Type**: `string`
- **Default**: `"Log"`
- **Values**: `"Log"` | `"Queue"`
- **Description**:
  - `"Log"`: Intercepts `IEmailSender`, dispatches immediately via SMTP, and records the delivery outcome (`Sent` or `Error`).
  - `"Queue"`: Reserved for a future release (asynchronous background queue processing). Currently sends directly in `"Log"` mode.

### `StoreBody`
- **Type**: `bool`
- **Default**: `true`
- **Description**: Controls whether the email body (plain text or HTML) is saved in the database.
- **Security Note**: If your site transmits high-sensitivity credentials (e.g. temporary OTP tokens or raw reset links), set this to `false` to log only header metadata (sender, recipient, subject, time, status, errors).

### `RetentionDays`
- **Type**: `int`
- **Default**: `30`
- **Description**: Number of days completed logs (`Sent`, `Error`, `Cancelled`) are kept in the database. Logs older than this threshold are purged when retention cleanup is triggered via the backoffice / Management API (`POST .../retention/cleanup`) or `IMailHubService.RunRetentionCleanupAsync()`. Setting to `0` disables cleanup.

### `MaxRetry` *(reserved for future queue mode)*
- **Type**: `int`
- **Default**: `3`
- **Description**: Reserved for future queue mode. Maximum number of retry attempts for failed deliveries.

### `RetryDelaySeconds` *(reserved for future queue mode)*
- **Type**: `int`
- **Default**: `60`
- **Description**: Reserved for future queue mode. Delay in seconds between successive retry attempts.

### `ProcessIntervalSeconds` *(reserved for future queue mode)*
- **Type**: `int`
- **Default**: `30`
- **Description**: Reserved for future queue mode. Polling interval in seconds for background queue processing.

### `ProcessingTimeoutSeconds` *(reserved for future queue mode)*
- **Type**: `int`
- **Default**: `300`
- **Description**: Reserved for future queue mode. Timeout in seconds before a stuck processing item is reclaimed.
