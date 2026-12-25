# Security Policy

## Reporting a vulnerability

If you find a security issue in FoodPilot, please report it privately through
GitHub (Security tab → Report a vulnerability) or contact the author via
[LinkedIn](https://www.linkedin.com/in/neerajsait/). Please do not open a
public issue for security reports, especially anything involving payments or
customer data.

## Notes

- Payment credentials are stored Fernet-encrypted; Razorpay webhooks are
  HMAC-verified.
- Secrets are supplied through environment variables and are never committed
  to this repository.
- The live demo uses demo data and demo accounts. Do not enter real personal
  or payment data into the demo deployment.
