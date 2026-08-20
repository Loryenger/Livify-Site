# Publishing the Livify support site

This directory is a standalone static site and requires no build step. Keep it in a separate public GitHub repository so the private Livify source repository does not need to be made public.

## Recommended zero-cost setup

1. Create a public repository named `Livify-Site` under the `Loryenger` account.
2. Copy the contents of this directory to the repository root.
3. Push the files to its `main` branch.
4. Open **Settings → Pages** in `Livify-Site`.
5. Under **Build and deployment**, select **Deploy from a branch**.
6. Select the `main` branch and the `/(root)` folder, then save.
7. In the repository's general settings, make sure **Issues** is enabled so customers can create support requests.

The expected URLs are:

- Home: `https://loryenger.github.io/Livify-Site/`
- Privacy Policy: `https://loryenger.github.io/Livify-Site/privacy.html`
- Support: `https://loryenger.github.io/Livify-Site/support.html`

Use the Privacy Policy and Support URLs in App Store Connect only after confirming that they load without signing in.

The support page uses the public `Livify-Site` issue tracker. Support requests are public, and the page warns users not to upload private media or personal information.
