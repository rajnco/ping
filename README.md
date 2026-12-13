# Terraform Cloud uptime alert

GitHub Actions workflows independently check `http://app.terraform.io` and
`http://yahoo.com` every hour and can each be started manually from the Actions
tab. An alert lists all websites that fail:

- `.github/workflows/terraform-uptime-email.yml` emails
  `rajkumar.natarajan@gmail.com` when its check fails after retries.
- `.github/workflows/terraform-uptime-email-msmtp.yml` is a separate email
  workflow that installs and sends through the `msmtp` command-line client.
- `.github/workflows/terraform-uptime-email-mailx.yml` is a separate email
  workflow that installs `s-nail` and sends through its `mailx`-compatible CLI.
- `.github/workflows/terraform-uptime-teams.yml` posts to the configured
  Microsoft Teams channel when its check fails after retries.

The three email workflows run independently; if all are enabled, a failed check
can send three email alerts.

To enable email alerts, add these repository Actions secrets:

- `SMTP_USERNAME`: the Gmail account used to send the alert
- `SMTP_PASSWORD`: a Google App Password for that account (not the regular
  account password)

All three email workflows use the `SMTP_USERNAME` and `SMTP_PASSWORD` secrets
and Gmail's SMTP server over SSL. The msmtp and mailx workflows install their
CLI clients on the Ubuntu runner only when an endpoint check fails. The
scheduled jobs must be enabled in the repository's GitHub Actions settings.

To enable Teams alerts, create a Teams workflow for the target channel using
the "When a Teams webhook request is received" trigger, then add its webhook
URL as the repository Actions secret `TEAMS_WEBHOOK_URL`.
