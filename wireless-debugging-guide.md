# BeziDrive wireless debugging setup

BeziDrive runs its own privileged service and does not require the Shizuku app.
Wireless debugging pairing authorizes that local privileged service. It is
separate from the six-digit browser pairing code used by Tesla to establish a
local WebRTC session.

## First-time Android pairing

1. Enable **Developer options** on the phone.
2. In BeziDrive, tap **Open Wireless debugging settings**.
3. Enable **Wireless debugging** and choose **Pair device with pairing code**.
4. Pull down the notification shade without leaving Settings.
5. Tap **Enter pairing code** in the BeziDrive notification and enter the
   six-digit code shown by Android.
6. Return to BeziDrive after the completion notification appears.

BeziDrive stores its ADB identity in the Android Keystore. Normal launches
reconnect automatically while Wireless debugging remains available. After a
phone reboot, BeziDrive waits for Wi-Fi and reconnects in the background. You
only need to open BeziDrive if an automatic recovery notification appears.

## Tesla browser pairing

1. Tap **Start server** in BeziDrive and connect Tesla to the phone hotspot or the
   same Wi-Fi network.
2. Open `https://drive.fbezita.com` in the Tesla browser.
3. On first use, approve the matching browser code on the phone that started
   the server. If the browser shows a phone approval button, use it to request
   a code. If the code is missing from the phone’s approval list, enter it
   manually on the phone. The browser’s PIN option accepts the separate six-digit
   pairing code displayed by BeziDrive.
4. The browser remembers a reconnect credential. Later sessions resume without
   entering a code while that credential remains valid.

The public site carries only the page and SDP/ICE signaling. Video, audio,
input, app lists, icons, and control messages use the local WebRTC connection.

## Troubleshooting

- Keep the Android pairing dialog open until BeziDrive reports success.
- If no Android code-entry action appears, allow BeziDrive notifications and
  local-network access, then reopen the pairing dialog.
- If Android revoked the ADB pairing, tap **Try again** in BeziDrive and repeat
  the first-time Android pairing steps.
- If the Tesla browser cannot reconnect, make sure mirroring is running on the
  phone and reload `drive.fbezita.com`. If the browser displays **Approve again
  on your phone**, use that action to restart browser approval. A successful
  approval still requires a working local network path for the video stream.
