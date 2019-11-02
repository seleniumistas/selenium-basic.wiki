# Setting up Web Drivers in Mac

## Download the drivers for Firefox/Chrome and locate them in `/usr/local/bin`

- Firefox: https://github.com/mozilla/geckodriver/releases
- Chrome: https://sites.google.com/a/chromium.org/chromedriver/downloads

## Enabling Safari driver

1. Make sure the driver is available in `/usr/bin` by typing:

```bash
ls /usr/bin/safari*
```

2. Open a Safari browser.

3. If you haven’t already done so, make the Develop menu available: Choose `Safari` > `Preferences`, and on the Advanced tab, check `Show Develop menu in menu bar` at the bottom of the popup.

4. Choose `Develop` > `Allow Remote Automation`.

5. Authorize `safaridriver` to launch the XPC service that hosts the local web server. To permit this, manually run `/usr/bin/safaridriver` once and follow the authentication prompt.
