# walkie-talkie-ptt

WaveLink PTT is a push-to-talk walkie-talkie that runs in a web browser. Voice travels between devices over Wi-Fi or the internet using WebRTC, so no radio hardware is needed and range is limited only by the network.

The whole app is one file, `walkie-talkie-ptt.html`. There is nothing to install.

## Quick start

1. Open `walkie-talkie-ptt.html` in Chrome, Edge, Firefox, or Safari (iOS 14.3 or later). Put the same file on every device that will use it.
2. Click **Enable Microphone** and allow access when the browser asks.
3. Copy your **Device ID** from the "My Device ID" box. It looks like `ptt-a7x9-92`.
4. On the other device, paste that ID into **Connect to Peer** and click **Link Device**.
5. Set both devices to the same channel number.
6. Hold **PUSH TO TALK** (or the Space bar) to talk. Release to listen.

Use headphones to avoid echo.

## Channels

A channel is a group. Devices on the same channel hear each other. Devices on a different channel are muted on your side.

- Change channels with the **CH −** and **CH +** buttons or the channel dropdown.
- **Scan** cycles through the channels. Press it again to stop on the current one.
- Your channel is sent to linked peers, so they can see which channel you are on.

## Controls

- **Push to Talk** (or hold Space): transmits while held.
- **Lock PTT**: keeps transmitting until you click again, so you don't have to hold the button.
- **Roger Beep**: plays a short tone when you release PTT.
- **PTT Tone**: plays a tone when you start transmitting.
- **VOX Hands-free**: transmits automatically when you speak. The **Squelch** slider sets how loud you need to be.
- **Volume**: playback volume for incoming voice.
- **Mute Speaker**: silences incoming voice without disconnecting.
- **Share Channel Invite**: shares your channel, Device ID, and the page link using the share menu, or copies the invite text.

Test buttons:

- **Test Local Loopback**: records 3 seconds from your microphone and plays it back. Use it to check your mic without a second device.
- **Play RX Sample**: plays a sample receive sound.

## Connecting devices

- Device IDs are random and change every time the page is reloaded, so share the new ID after each reload.
- Both devices need the page open and an internet connection.
- Devices find each other through the free PeerJS signaling service (0.peerjs.com). Voice then travels directly between the devices.
- To talk to several people, link each one by Device ID. The network panel lists every linked peer.
- **Disconnect** drops all linked peers.
- For a quick test, put two devices on the same Wi-Fi, set the same channel, and link them.

## Microphone access

Browsers only allow microphone access on secure pages, meaning `https://` or `localhost`. If a device opens the file from a plain `http://` address, the microphone will be blocked.

Two ways around this:

- Host the file on any HTTPS server.
- Turn on GitHub Pages for this repo (Settings → Pages → Deploy from a branch → `main`). The app will then be at `https://no152458.github.io/walkie-talkie-ptt/walkie-talkie-ptt.html`.

Keep the page open and in the foreground. Phones may pause audio when the browser is in the background.

## Troubleshooting

- **Microphone blocked:** allow the microphone in the browser's site settings, then click **Enable Microphone** again.
- **"Peer not found":** check the Device ID for typos, and make sure the other device has the page open. IDs change on reload.
- **Linked but no audio:** check that both devices are on the same channel, that the speaker is not muted, and that volume is up. Run the loopback test to confirm your mic works.
- **Linked on Wi-Fi but not across networks:** see the limitations below.

## Limitations

- The app uses public STUN servers only and has no TURN relay. On some networks, such as strict corporate firewalls and some mobile carriers, direct connections fail and voice will not get through.
- Channels are a filter in the app, not a separate network. Each device still receives voice from every linked peer and mutes the ones on other channels.
- Voice is encrypted in transit by WebRTC (DTLS-SRTP). Setup relies on the PeerJS signaling service, which does not handle audio.

## Known issues

- With **Radio Filter** on, incoming voice may play twice, once filtered and once unfiltered. Turn Radio Filter off during calls until this is fixed.

## Technical notes

- Audio uses Opus, the standard WebRTC audio codec.
- Two libraries load from CDNs at runtime: PeerJS 1.5.4 from unpkg, and fonts from Google Fonts. The page needs internet access to load them.
- There is no backend in this repo. Nothing is stored on a server.
