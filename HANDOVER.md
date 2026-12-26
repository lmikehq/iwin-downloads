# Technical handover: iwin-downloads

Recipient: BukunmiPeter. Scope: IWin and DotsLens only.

## Deployment and verification

Distribution-only repository; no application runtime or environment variables required. Build signed universal APK from lmikehq/iwin using its README. Verify signature and upgrade compatibility before uploading iWin-Android.apk to a GitHub release. Keep latest download URL working or update links after transfer. Test Android 7+ and existing installation upgrade without uninstalling. Preserve signing credentials securely; never commit keystores. Paystack is currently documented as sandbox.

## Ownership checklist

- Accept GitHub collaborator invitation or repository transfer from Settings.
- Clone the repository and retain branches, tags and releases.
- Obtain project-specific hosting, database, storage, DNS, payment, OAuth and signing access where applicable. Transfer credentials through a secure channel, not Git.
- Record actual production settings from the hosting dashboard; examples are not production credentials.
- Back up and verify restoration before cutover. Keep old deployment available until acceptance; rollback by restoring the previous routing and compatible release.
- Verify recipient access and billing ownership before removing agency access.

## Limitations

This guide is based on repository README and package configuration. Live hosting, secret values, complete environment inventory and production tests have not been verified. See README and existing configuration for additional details.
