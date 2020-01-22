Right now Floodspark can detect, and block or honeypot:
- Tor browser, with minor delay
- Chrome Incognito, with minor delay, over HTTPS
- Firefox Private Browsing
- Chrome-Selenium in its default configuration
- cURL in its default configuration
- Wget in its default configuration

Once detected, the offending IP will be blacklisted for 10 minutes.

Floodspark's ELK serves two purposes: it is an analyst dashboard supporting search and visualizations, and it itself is monitored by Floodspark, serving as a data source / sensor.

***

Here are future features: https://github.com/GSMcNamara/Floodspark/issues