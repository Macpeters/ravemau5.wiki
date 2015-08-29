# Prepare Mac
1. Install Xcode

2. Certification
    * keychain access - certificate assistant - request a certificate from a certificate authority.  Use the default options.  You get a yellow self-signed certificate
    * download ios developer certificate, click to install
    * In Xcode, preferences, accounts, view details, click refresh
    * in keychain/certificates, click each certificate to show key, right click, info, allow all applications

3. Allow Remote login
  * System Preferences, sharing, remote login, all users

4. Setup GameMaker / Mac connection
    * In preferences, mac osx fill in IP, username, and password for mac.  Check Mac Connection.  Should be OK.
    *  Global game Settings, ios, refresh from mac

5. Setup Hardware
    * mac should be on and awake
    * ithing should be plugged and unlocked


**Troubleshooting:**

* Xcode accounts, details shows **Missing private key** (delete existing identities (keychain, keys) then in xcode, preferences, accounts, view details, click refresh

* **Failed to connect** (buttonPressed) outlet from (AppDelegate) to (NSButton): 
     * missing setter or instance variable: delete invalid certificates
     * ensure valid provisioning profiles are selected under global game settings, ios, provisioning

* **CodeSign error**: code signing is required for product type 'Application', No matching provisioning profiles found for the devices: ipad
     * Check that the devices is registered on apple developers (udid in itunes, summary, click on serial number)
     * in Xcode, click app name (where it says 2 targets, IOS SDK 8.4) and check the first box, the team dropdown should not have an error.  Click that and fix, revoke and request, fix issue until it goes black.  Select a team (myself)
     * reset the device provisioning profile: from Xcode, window devices, delete the profile.  In apple developers site, re add the device
     * Re create the profile: In apple developers, under provisioning profiles > development, click + sign, select ios app type, app id, all the devices, add relevant and descriptive name, continue.  Download, refresh xcode, profit.

## Submitting To App Store
* click xarchive to open in xcode
* chose the new one from the list (will be at the top) and validate/submit to app store
* if error: "Redundant binary upload.  There already exists a binary upload with version ...", change version number in gamemaker, build again, and repeat

