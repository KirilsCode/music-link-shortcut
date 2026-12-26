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

[Install the shortcut via iCloud](https://www.icloud.com/shortcuts/0acc9bc6013841c6ba1630154381c173), review it in Shortcuts, and tap **Add Shortcut**.

### Add to Control Center

On a compatible iOS version, follow these steps after installing the shortcut.

#### 1. Add a control

Open Control Center, enter editing mode, and tap **Add a Control**.

<img src="./IMG_7587.PNG" alt="Add a Control in Control Center" width="240">

#### 2. Find Run Shortcut

Search for Shortcuts and tap **Run Shortcut**.

<img src="./IMG_7588.PNG" alt="Run Shortcut in the control picker" width="240">

#### 3. Choose a shortcut

Tap **Choose** in the Run Shortcut configuration.

<img src="./IMG_7589.PNG" alt="Choose a shortcut for the control" width="240">

#### 4. Select Share music

Select **Share music** from My Shortcuts. If you renamed it, select your installed shortcut's name.

<img src="./IMG_7590.PNG" alt="Share music selected in My Shortcuts" width="240">

#### 5. Finish

Exit editing mode. The Share music control is now available in Control Center.

<img src="./IMG_7591.PNG" alt="Share music added to Control Center" width="240">

You can also run the shortcut directly from the Shortcuts app.

## How to use

1. Open Spotify, Apple Music, or YouTube Music and copy a direct link to a track.
2. Open Control Center and tap **Share music**.
3. Choose the music service you want to convert the link to.
4. The shortcut sends the source link to Lynx and copies the converted link automatically.
5. Paste the result wherever you need it.

The converted link replaces the original link in your clipboard. The shortcut removes the extra Lynx attribution text from the copied result and does not open the Share sheet.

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
