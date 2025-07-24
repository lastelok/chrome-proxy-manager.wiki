# Privacy Policy for Proxy Manager Extension

**Last updated: July 24, 2025**

## Overview

Proxy Manager is a Chrome extension that helps users manage proxy connections with WebRTC leak protection. We are committed to protecting your privacy and being transparent about how our extension works.

## Information We Collect

### Data Stored Locally
Our extension stores the following information **locally on your device only**:
- Proxy server profiles (names, IP addresses, ports, connection types)
- Authentication credentials (usernames and passwords) for proxy servers
- WebRTC protection settings
- Cached country information for IP addresses

### Data We DO NOT Collect
- We do not collect, store, or transmit any personal information to external servers
- We do not track your browsing history or website visits
- We do not collect analytics or usage statistics
- We do not share any data with third parties

## External Services

Our extension may make requests to the following external services:
- **ipinfo.io** - To determine the country location of proxy server IP addresses
- **flagcdn.com** - To display country flags in the user interface
- **postman-echo.com** - For proxy server connectivity testing

These requests only contain IP addresses of proxy servers you configure and are used solely for displaying geographic information and testing connectivity.

## Data Storage

All data is stored locally using Chrome's secure storage APIs:
- Proxy profiles and settings are stored in `chrome.storage.local`
- No data is synchronized across devices unless you enable Chrome sync
- You can delete all stored data by removing the extension

## Permissions Explained

Our extension requires the following permissions:
- **proxy** - To configure Chrome's proxy settings
- **storage** - To save your proxy profiles locally
- **privacy** - To configure WebRTC leak protection
- **declarativeNetRequest** - To handle proxy authentication
- **webRequest** - To manage proxy authorization
- **host_permissions** - To apply proxy settings to all websites

## WebRTC Protection

Our extension includes WebRTC leak protection that:
- Blocks WebRTC APIs that could reveal your real IP address
- Uses Chrome's privacy API to disable non-proxied UDP connections
- Does not collect or transmit any information about blocked requests

## Your Rights

You have the right to:
- View all data stored by the extension in Chrome DevTools
- Delete all stored data by removing the extension
- Disable specific features like WebRTC protection
- Export your proxy profiles for backup purposes

## Data Security

- All authentication credentials are stored securely using Chrome's encrypted storage
- Passwords are handled using Chrome's built-in credential management
- No sensitive data is transmitted over the network

## Children's Privacy

Our extension is not intended for use by children under 13 years of age. We do not knowingly collect personal information from children under 13.

## Changes to This Policy

We may update this privacy policy from time to time. Any changes will be reflected in the "Last updated" date above. Continued use of the extension after changes constitutes acceptance of the updated policy.

## Open Source

This extension is open source and available for review at: [Your GitHub Repository URL]

## Contact

If you have questions about this privacy policy, please contact us through the GitHub repository issues page.

---

**Note:** This extension operates entirely within your browser and does not have a backend server or database. All functionality is local to your device.