# Ghost Streaming Studio

**Created by [jgjgbooks.com](https://www.jgjgbooks.com)**

Make your stream your own. Ghost Streaming Studio is a local-first Windows broadcasting studio for gamers, creators and virtual streamers, designed to stream to YouTube, Twitch, Kick and custom RTMP/RTMPS destinations without a mandatory paid relay or subscription.

**Version 0.8.7 · Windows 10/11 x64 · Development preview**

[Releases & downloads](https://github.com/bitsbb01/Ghost-Streaming-Studio/releases) · [Quick start](docs/START-HERE.txt) · [Full user guide](docs/USER-GUIDE.md) · [Add-ons](addons/README.md) · [Report an issue](https://github.com/bitsbb01/Ghost-Streaming-Studio/issues)

![Ghost Streaming Studio — Christmas Workshop, Santa avatar with transparent background and broadcast preview](screenshots/studio-christmas.webp)

## New in version 0.8.7

- **Scrolling text overlay:** enable or disable, drag and resize on the broadcast canvas, customize text, font size, color, background opacity, scrolling speed and direction.
- **Donation overlay:** choose text, a transparent animated tip jar, or both; independently toggle the text background box.
- **Animated tip jar:** falling coins, glow and bounce, adjustable animation duration, optional sound and a Test Donation button.
- **Donation events:** an authenticated local event bridge can trigger animations after a trusted payment provider or relay confirms a successful donation. A PayPal link alone does not provide payment notifications; live payment integration must be configured and tested separately.
- **About Us:** accessible below Settings, with the Ghost banner, Studio information, JGJG Books and creator channel links.

## What you can do

- Capture an individual game or application window, screen or webcam; choose a different capture source for each gameplay scene.
- Stream to multiple services at the same time using separate direct connections, or record locally.
- Create your own scenes, choose matching overlays, position elements and switch between Live Gameplay, Just Chatting, Starting Soon, Be Right Back, Intermission, Stream Ending and Offline.
- Choose from **150 built-in themes and 200 microphone-reactive 3D-style avatars**; with both expansion collections installed, browse 650 themes and 700 avatars. No webcam required.
- Add motion to your broadcast with animated overlays, backgrounds, effects and alternate scenes. Disable animation to return to the original theme.
- Read and reply to connected Twitch and YouTube chats in one panel; use a floating player chat monitor or optional viewer-facing chat overlay.
- Mix microphone, captured audio and a soundboard with applause, chime, victory, drum hit and signal. Built-in avatars can animate attached arms when applause plays.
- Try 27 local voice effects, optional local RVC v2 voice conversion and experimental automatic profanity bleeping.
- Create a Buy Me a Coffee support overlay using your own payment link or PayPal donation page. Viewers can scan the QR code or use a link in the stream description; video pixels themselves are not clickable.
- Remember streaming keys on Windows using local user-account protection. The Dashboard / guide buttons show where to find each destination's key.

## Download and install

Get the Windows installer or complete backup ZIP from [GitHub Releases](https://github.com/bitsbb01/Ghost-Streaming-Studio/releases) or use the direct download links below. See [the full user guide](docs/USER-GUIDE.md) for setup, upgrades and troubleshooting.

| Release file | What it contains |
| --- | --- |
| [Ghost-Streaming-Studio-Setup-0.8.7-Windows-x64.exe](https://github.com/bitsbb01/Ghost-Streaming-Studio/releases/download/v0.8.6/Ghost-Streaming-Studio-Setup-0.8.7-Windows-x64.exe) | Configured standalone Windows installer (Twitch + YouTube account integration) |
| [Ghost-Streaming-Studio-Setup-0.8.7-Windows-x64.zip](https://github.com/bitsbb01/Ghost-Streaming-Studio/releases/download/v0.8.6/Ghost-Streaming-Studio-Setup-0.8.7-Windows-x64.zip) | Configured complete program backup, including setup and launch files |
| [Ghost-Studio-Complete-500-Themes-500-Avatars.zip](https://github.com/bitsbb01/Ghost-Streaming-Studio/releases/download/v0.8.6/Ghost-Studio-Complete-500-Themes-500-Avatars.zip) | Ten themed add-on packs; 500 additional themes and 500 avatars |
| [Ghost-Studio-Complete-Animated-Collection-200-Sets.zip](https://github.com/bitsbb01/Ghost-Streaming-Studio/releases/download/v0.8.6/Ghost-Studio-Complete-Animated-Collection-200-Sets.zip) | One complete collection of 200 animated scene sets |
| [Ghost-Streaming-Studio-Expansion-Catalogue.pdf](https://github.com/bitsbb01/Ghost-Streaming-Studio/releases/download/v0.8.6/Ghost-Streaming-Studio-Expansion-Catalogue.pdf) | Illustrated catalogue of the theme and avatar expansions |
| [SHA256SUMS-Configured.txt](https://github.com/bitsbb01/Ghost-Streaming-Studio/releases/download/v0.8.6/SHA256SUMS-Configured.txt) | Legacy v0.8.6 checksums; not applicable to the new v0.8.7 downloads |

GitHub's automatically generated **Source code** archives contain the repository documentation and screenshots; for the full program use the Windows backup ZIP above.

**Requirements:** Windows 10 or 11 x64, a current Edge or Chrome browser, Node.js 20+ and FFmpeg. Setup checks the dependencies, offers Node.js LTS if missing, and downloads and verifies FFmpeg if needed. Internet is required for first-time dependency installation, account authorization and broadcasting. The Windows executables are unsigned development builds.

1. Close Ghost if upgrading. Run the standalone setup EXE, or extract the backup ZIP and run Setup.exe.
2. Open Ghost from the desktop or Start menu. Double-click a scene to open its settings.
3. Choose your game window, theme and avatar, then enable your microphone or camera if desired.
4. Pick your destinations, follow their Dashboard / guide instructions and save the stream keys locally.
5. Check the output and audio, then make a private or unlisted test recording/stream before going live.

**Account integration:** The public *Configured* Windows installer and ZIP include the publisher's Google Desktop OAuth configuration and built-in Twitch integration. Open Chat and select Connect with Twitch or Connect with YouTube, then authorize your own account. Users do not need to register a developer application. Google consent/verification or testing status and API quotas still apply. RTMP streaming uses the platform's own ingest URL and stream key independently of chat sign-in; actual platform authorization must be tested on your own device.

## Screenshot gallery

### Themes — 650 choices after installing all theme expansions
![Theme library with esports, cyberpunk, horror, fantasy, space and other designs](screenshots/theme-gallery.webp)

### Motion — animated overlays and backgrounds
![Motion collection in the studio](screenshots/motion-overlays.webp)

### Avatars — 700 choices after installing all avatar expansions
![Holiday avatar gallery: Santa, Mrs Claus, elf, reindeer, snowman and more](screenshots/avatar-gallery.webp)

### Unified chat
![Combined chat and reply panel with optional broadcast overlay](screenshots/unified-chat.webp)

### Streaming destinations
![YouTube, Twitch and Kick streaming destination settings with hidden saved keys](screenshots/streaming-destinations.webp)

### Voice effects, AI voice and soundboard
![Voice presets, applause controls, soundboard and local AI voice library](screenshots/voice-effects.webp)

### Output settings
![Resolution, FPS, bitrate, encoder, microphone and camera settings](screenshots/output-settings.webp)

## Add-ons and custom packs

Install extra themes and avatars from the Themes or Avatars panel; extract the ZIP first, then import the ten `.ghostpack` files. For animations, extract the complete motion collection ZIP, open Motion, and import the single `.ghostmotion` file. [View the pack list and full catalogue of names](addons/README.md).

## Important notes

Ghost is a development preview, not a fully tested replacement for every feature of other broadcasting software. The avatars are illustrated 3D-style portraits composited and animated in 2D, not fully rigged 3D meshes. Imported static portraits do not have articulated arms. Background removal is best with existing transparent artwork; arbitrary pictures may retain baked-in backgrounds.

Direct multistreaming uses your own upload bandwidth and encoding resources. Platform requirements, terms, accounts and authorization still apply; test your targets individually. Automatic speech censorship is experimental, may miss words, and introduces a configurable delay. Automatic bleeping and AI voice conversion are mutually exclusive; the optional local voice engine requires additional shared files and compatible hardware. Only use voice models you have permission to use; external model links are not verified or redistributed here. Basic streaming, recording, overlays and effects do not require a paid inference service. Live platform connections and Windows-specific behavior should be tested on your own hardware.

For detailed instructions and limitations, read the [user guide](docs/USER-GUIDE.md). Never upload stream keys, access tokens, or private OAuth credential files to a public repository.

## Credits and support

Follow Bitsbb01: [YouTube](https://www.youtube.com/@Bitsbb01) · [Twitch](https://www.twitch.tv/bitsbb01) · [Kick](https://kick.com/bitsbb01).

Created by **[jgjgbooks.com](https://www.jgjgbooks.com)**. If you enjoy the studio and wish to support its development, you can [buy the creator a coffee](https://www.paypal.com/ncp/payment/9BD8S6ZK3LUC8).

Third-party components retain their respective licenses, included in the distribution. A public repository is not an open-source license for Ghost itself.

I've added all the links etc to [jgjgbooks.com](https://www.jgjgbooks.com/apps/ghost-streaming-app), So you can go there and download the main exe and addons etc.
