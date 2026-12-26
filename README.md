# Music Link Shortcut

An Apple Shortcut for iPhone that converts track links between Spotify, Apple Music, and YouTube Music using the Lynx API. Start it from Control Center and get the converted link directly on your clipboard.

[Install via iCloud](https://www.icloud.com/shortcuts/0acc9bc6013841c6ba1630154381c173)

## Features

- Reads the source link from the clipboard.
- Supports launching from iPhone Control Center.
- Lets you choose the destination music service.
- Copies the converted link automatically, with the extra Lynx attribution text removed.
- Leaves the result on the clipboard without opening the Share sheet.

## Installation

1. Open the iCloud installation link on your iPhone.
2. Review the shortcut in the Shortcuts app and tap **Add Shortcut**.
3. Open Control Center by swiping down from the top-right corner of the screen.
4. Touch and hold an empty area, then tap **Add a Control**.
5. Find the Shortcuts control, add it, and select this shortcut as its action.

Control Center customization requires a compatible iOS version. You can also run the shortcut directly from the Shortcuts app.

## How to use

1. Copy a direct link to a track from a supported music service.
2. Open Control Center and tap the shortcut.
3. Select the destination service.
4. Paste the converted link wherever you need it.

The shortcut reads the clipboard, sends the music link to Lynx for conversion, removes the additional attribution text from the result, and copies the new link to the clipboard.

## Supported conversions

| Source | Destination |
| --- | --- |
| Spotify | Apple Music |
| Spotify | YouTube Music |
| Apple Music | Spotify |
| Apple Music | YouTube Music |
| YouTube Music | Spotify |
| YouTube Music | Apple Music |

## Requirements and limitations

- An iPhone with the Shortcuts app and an internet connection.
- A supported direct track link in the clipboard.
- Access to Lynx for the conversion request. iOS may ask for clipboard or network permissions when running the shortcut.

Conversion depends on the third-party Lynx API. Availability, rate limits, and matching results are outside this shortcut's control. A matching track may be unavailable on the destination service or in your region.

## Privacy

The music link from your clipboard is transmitted to Lynx to request a conversion. Review the third party's privacy practices before using the shortcut with links you consider private.
