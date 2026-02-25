# Troubleshooting & Tips

Running bots on Instagram requires a strategic approach to avoid being flagged.

## Common Error Codes

| Error | Meaning | Solution |
| :--- | :--- | :--- |
| `feedback_required` | Instagram blocked the action (Spam). | Stop actions for 24h & rotate proxies. |
| `checkpoint_required` | Suspicious login detected. | Use the Checkpoint Verification API. |
| `429 Too Many Requests` | IP rate-limiting. | Increase your intervals or use better proxies. |
| `UserInvalidCredentials` | Wrong pass or IP blacklisted. | Verify pass manually; if OK, use Cookie Login. |

## 🛡 Stealth Tips

1.  **Use Residential Proxies**: Data center IPs are often pre-blacklisted by Instagram.
2.  **Jitter Settings**: Airoza includes "Neural Jitter" (random 0-10s delays) on webhook pulses.
3.  **Warming Up**: Don't start a new account with 1,000 likes. Start with 10-20/day and increase gradually.
4.  **Device Consistency**: Airoza mimics a consistent device fingerprint for each account. Don't swap devices too often.

## 🚧 Handling Checkpoints
If an account hits a checkpoint:
1.  Call `/auth/challenge-send-otp`.
2.  Receive the code on your email/SMS.
3.  Submit it via `/auth/challenge-submit-code`.
4.  The node will automatically re-link as "Active".
