---
layout: default
title: SmartyV Privacy Policy
---

# SmartyV Privacy Policy

Last updated: 2026-12-30

## Who we are
SmartyV is an Android TV / Google TV app published by BeSmarty, an individual developer. Contact: rafaelborja@gmail.com. Website: https://rafaelborja.github.io/besmarty/smartyv/

## What SmartyV does
SmartyV turns your Android TV, Google TV or streaming box into a Matter smart-home device that controllers such as Home Assistant, Google Home, Apple Home or SmartThings can control (power, volume, apps, playback, on-screen messages, optional camera and microphone features, light level, remote battery).

## The short version
- We run no server for SmartyV and receive none of your data.
- SmartyV has no advertising, no analytics and no crash-reporting service, and we do not sell or share your data.
- Camera and microphone analysis happens on your TV.
- The only time SmartyV sends your content to the internet is if you turn on Google Drive upload; it then goes to your own Google Drive.

## What the app accesses and why
- **Camera (optional).** A USB camera attached to your TV can be used for motion and person detection and for recording clips. Frames are analysed on the device. Off by default.
- **Microphone (optional).** Used for sound detection and as the audio of recorded clips. Audio is analysed on the device. It leaves the TV only as part of clips you upload to your own Google Drive, or of a camera stream you chose to share with a controller.
- **Clips.** Saved on your TV in the app's own storage folder, or on a removable drive you choose. Oldest clips are deleted automatically according to your storage settings.
- **Google Drive (optional, off by default).** If you sign in with Google and turn it on, SmartyV uploads recorded clips and their preview pictures to a folder named "SmartyV" in your own Google Drive. It uses the narrow `drive.file` permission, which only lets the app see files it created. You can delete files at any time in Drive. The app moves date folders older than the number of days you set (30 by default) to your Drive trash. Google's handling of your Drive is governed by Google's privacy policy.
- **Matter and your network.** Matter controllers you pair with exchange commands and status with the TV on your local network. Pairing credentials are stored in the app's private storage. If you use a cloud-linked controller (for example Google Home), that controller's own privacy policy applies to what it stores.
- **Device identifier.** SmartyV reports a serial number to Matter controllers. It is a 16-character code derived from your device's Android ID by a one-way hash; it is not your hardware serial number.
- **Installed apps.** SmartyV lists the apps you can open on the TV so controllers can start them. This stays on your network.
- **Buttons of your remote (optional, off by default).** If you turn on "SmartyV remote buttons" in the TV's accessibility settings, SmartyV sees which button of the remote is pressed, to do what you chose for it: open an app, or tell your smart home over your local network. It cannot read the screen. SmartyV does not save the buttons and sends nothing to the developer. Presses sent to your smart home can appear for a short time in the TV's own temporary system log; logs you save from SmartyV leave them out. You can turn it off at any time in the TV's settings.
- **Logs.** The app's logs stay on your TV. An optional "Save logs" mode writes them to the app's folder. They are uploaded only if you turned on Google Drive and choose to copy them there, to your own Drive. They are never sent to the developer.

## What stays on the device
Camera frames, microphone audio, detection results, logs, settings and Matter keys never leave the TV except as described above (Drive upload you enabled, and what a Matter controller on your network asks for, such as a camera stream you chose to share).

## Retention and deletion
Everything is stored on your TV. Clearing the app's data or uninstalling SmartyV deletes it. Clips on a removable drive in the app's folder are removed on uninstall or manually. Files in Google Drive are yours; delete them in Drive or revoke access at https://myaccount.google.com/permissions. To remove the TV from a controller, remove it in the controller. Since we hold no data, there is nothing on our side to delete; write to rafaelborja@gmail.com with any request.

## Children
SmartyV is not directed to children and does not knowingly collect any personal information from anyone.

## Permissions
- Camera: use a USB camera for motion/person detection and clips.
- Record audio: sound detection and clip audio.
- Internet and network state: local network communication with Matter controllers and optional Google Drive upload.
- Wi-Fi multicast and Wi-Fi state: discover and be discovered by Matter controllers.
- Bluetooth (connect, advertise): pairing (commissioning) over Bluetooth, and your remote: read its battery, make it beep, and load your TV brand's infrared codes into it when you ask.
- Foreground service (connected device, camera, microphone): keep the Matter server and the optional camera/microphone running while the TV is on.
- Receive boot completed: start after the TV restarts.
- Wake lock and turn screen on: wake the screen to show a message.
- Display over other apps: show on-screen messages and alerts.
- Notification access (optional): read media sessions to report "now playing"; notification content is not read.
- Accessibility service (optional): see which button of the remote is pressed, as described above. It cannot read the screen.

## Changes
We will post changes on this page and change the date above.

## Contact
BeSmarty, rafaelborja@gmail.com, https://rafaelborja.github.io/besmarty/smartyv/
