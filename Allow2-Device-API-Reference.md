# Allow2 Device API Reference

The Allow2 Device API is designed for use by SINGLE ACCOUNT devices and services.

Examples of perfect candidates for using this API (and SDKs) are:
* Apps on devices, like browser apps, games, etc.
* Devices like gaming consoles in the home, home routers, home PCs, etc.

The intention is, one person will buy these and set up access for their children.

For other cases, where multiple people will use the device or service with different parent accounts, the Service API and SDKs are more suitable.

## Pairing

(Copy in from Allow2Node to start this)

When a new app is downloaded, or a device is being configured to use the Allow2 platform it needs to first be "paired".

example:

## API reference:

### https://app.allow2.com/home/changeDayType
post:
id: dayType to rename
name: new name for the dayType

