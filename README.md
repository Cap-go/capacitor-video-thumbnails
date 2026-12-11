# @capgo/capacitor-video-thumbnails

Create thumbnail images from local or remote videos in your Capacitor app, for galleries, upload previews and video lists.

<a href="https://capgo.app/?ref=plugin_video_thumbnails"><img src="https://capgo.app/readme-banner.svg?repo=Cap-go/capacitor-video-thumbnails" alt="Capgo - Build Capacitor apps with AI, ship updates instantly" /></a>

<div align="center">
  <p><b>Capgo</b>: push fixes to your Capacitor users in minutes, build signed iOS and Android apps without a Mac, and roll back in one click.</p>
  <h2><a href="https://capgo.app/register/?ref=plugin_video_thumbnails">➡️ Get started for free</a></h2>
  <p>14-day unlimited free trial. No credit card required</p>
</div>

> 🤖 **Building with an AI coding agent?** Install [Capgo skills](https://capgo.app/skills/?ref=plugin_video_thumbnails) so Claude Code, Codex, Cursor, Copilot, or Gemini CLI know how to install and use `@capgo/capacitor-video-thumbnails` in your Capacitor app: `npx skills add Cap-go/capgo-skills`. Then ask your agent: *"Add @capgo/capacitor-video-thumbnails to my Capacitor app and wire it up."* [Agent setup guides](https://capgo.app/agents/?ref=plugin_video_thumbnails) · [Hosted MCP](https://capgo.app/docs/ai/mcp/?ref=plugin_video_thumbnails)

<p align="center">
  <img src="https://raw.githubusercontent.com/Cap-go/capacitor-video-thumbnails/main/assets/github-social-preview.png" alt="@capgo/capacitor-video-thumbnails for Capacitor apps" width="300" />
</p>

## Built and maintained with AI

We build, improve and fix our plugins with heavy use of AI, so issues usually get fixed in under a day and pull requests get feedback the same day. A human still reviews, tests and merges 50+ pull requests daily.

- Most plugin issues get a fix pull request the same day, often within a couple of hours, and are usually resolved in one to two days.
- Every pull request goes through our AI review system, usually within minutes.
- Our AI pre-checks tests, code review, conventions and security, then a human reviews, tests and merges.
- A human, Martin, reviews, tests and merges 50+ pull requests every day.
- In the last 90 days, 95% of plugin issues were resolved.

[Learn more about how we build with AI](https://capgo.app/docs/plugins/ai-engineering/)

## Key features

- **One call**: `getThumbnail()` returns an image of the video frame.
- **Pick the frame**: `time` sets the position in milliseconds.
- **Quality**: set the image `quality`.
- **Remote videos**: pass HTTP `headers` for protected URLs on iOS and Android.
- **Platforms**: iOS, Android and Web. iOS uses AVFoundation, Android uses `MediaMetadataRetriever`, web uses a video element and canvas.

## Why Capacitor Video Thumbnails?

Extract thumbnail images from videos at specific time positions:

- **Local & Remote Videos** - Works with both file:// paths and http(s):// URLs
- **Custom Time Position** - Extract frame at any millisecond timestamp
- **Quality Control** - Adjustable JPEG compression quality
- **HTTP Headers Support** - Custom headers for authenticated video sources
- **Cross-platform** - Consistent API across iOS, Android, and Web

Perfect for video galleries, media players, video editors, and any app that needs video preview images.

## Documentation

The most complete doc is available here: https://capgo.app/docs/plugins/video-thumbnails/

## Compatibility

| Plugin version | Capacitor compatibility | Maintained |
| -------------- | ----------------------- | ---------- |
| v9.\*.\* | v9.\*.\* | ✅ |
| v8.\*.\* | v8.\*.\* | On demand |
| v7.\*.\*       | v7.\*.\*                | On demand   |
| v6.\*.\*       | v6.\*.\*                | ❌          |
| v5.\*.\*       | v5.\*.\*                | ❌          |

> **Note:** The major version of this plugin follows the major version of Capacitor. Use the version that matches your Capacitor installation (e.g., plugin v9 for Capacitor 9). Only the latest major version is actively maintained.

## Migrating from v8 to v9

v9 of `@capgo/capacitor-video-thumbnails` targets Capacitor 9. Update Capacitor and this plugin together, then sync the native projects:

```bash
npm install @capacitor/core@^9.0.0 @capacitor/cli@^9.0.0 @capacitor/ios@^9.0.0 @capacitor/android@^9.0.0 @capgo/capacitor-video-thumbnails@^9.0.0
npx cap sync
```

Capacitor 9 needs Node.js 24+, iOS 16+ (Xcode 27) and Android minSdk 26 / compileSdk 37. Follow the official [Capacitor 9 update guide](https://capacitorjs.com/docs/updating/9-0) for the app side changes.

No plugin API was removed: the JavaScript API of v9 is the same as v8.

## Install

You can use our AI-Assisted Setup to install the plugin. Add the Capgo skills to your AI tool using the following command:

```bash
npx skills add https://github.com/cap-go/capacitor-skills --skill capacitor-plugins
```

Then use the following prompt:

```text
Use the `capacitor-plugins` skill from `cap-go/capacitor-skills` to install the `@capgo/capacitor-video-thumbnails` plugin in my project.
```

If you prefer Manual Setup, install the plugin by running the following commands and follow the platform-specific instructions below:

```bash
npm install @capgo/capacitor-video-thumbnails
npx cap sync
```

## Requirements

- iOS: iOS 15.0+
- Android: API 24+ (Android 7.0+)
- Web: Modern browsers with HTML5 video support

## API

<!-- capgo-related-plugins:start -->
## Related Capgo Plugins

### Need more features? Full-suite Capgo plugins

This plugin is a focused, lightweight package. If you need a broader native feature set in one plugin:

- [`@capgo/capacitor-ffmpeg`](https://github.com/Cap-go/capacitor-ffmpeg) ([docs](https://capgo.app/docs/plugins/ffmpeg/)) — Need more than Extracting thumbnail frames from video files at specific timestamps? `@capgo/capacitor-ffmpeg` includes this plus Full video re-encoding and media conversion via FFmpeg.

### Complementary Capgo plugins

- [`@capgo/capacitor-video-player`](https://github.com/Cap-go/capacitor-video-player) ([docs](https://capgo.app/docs/plugins/video-player/)) — Generate preview frames for videos played in `capacitor-video-player` using `capacitor-video-thumbnails`.

<!-- capgo-related-plugins:end -->

<docgen-index>

* [`getThumbnail(...)`](#getthumbnail)
* [`getPluginVersion()`](#getpluginversion)
* [Interfaces](#interfaces)
* [Type Aliases](#type-aliases)

</docgen-index>

<docgen-api>
<!--Update the source file JSDoc comments and rerun docgen to update the docs below-->

Capacitor Video Thumbnails Plugin interface for generating video thumbnails.

### getThumbnail(...)

```typescript
getThumbnail(options: VideoThumbnailsOptions) => Promise<VideoThumbnailsResult>
```

Generate a thumbnail image from a video file at a specific time position.

| Param         | Type                                                                      | Description                            |
| ------------- | ------------------------------------------------------------------------- | -------------------------------------- |
| **`options`** | <code><a href="#videothumbnailsoptions">VideoThumbnailsOptions</a></code> | - Options for generating the thumbnail |

**Returns:** <code>Promise&lt;<a href="#videothumbnailsresult">VideoThumbnailsResult</a>&gt;</code>

**Since:** 8.0.0

--------------------


### getPluginVersion()

```typescript
getPluginVersion() => Promise<{ version: string; }>
```

Get the native Capacitor plugin version.

**Returns:** <code>Promise&lt;{ version: string; }&gt;</code>

**Since:** 8.0.0

--------------------


### Interfaces


#### VideoThumbnailsResult

Result of thumbnail generation.

| Prop         | Type                | Description                                                                                                     |
| ------------ | ------------------- | --------------------------------------------------------------------------------------------------------------- |
| **`uri`**    | <code>string</code> | The local URI path to the generated thumbnail image. This can be used directly in img tags or Image components. |
| **`width`**  | <code>number</code> | Width of the generated thumbnail in pixels.                                                                     |
| **`height`** | <code>number</code> | Height of the generated thumbnail in pixels.                                                                    |


#### VideoThumbnailsOptions

Options for generating a video thumbnail.

| Prop            | Type                                                            | Description                                                                                                                                                                      |
| --------------- | --------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`sourceUri`** | <code>string</code>                                             | The URI of the video file. Can be a local file path or a remote URL. For local files, use file:// protocol or absolute path. For remote files, use http:// or https:// protocol. |
| **`time`**      | <code>number</code>                                             | The time position in milliseconds from which to extract the thumbnail. Defaults to 0 (first frame).                                                                              |
| **`quality`**   | <code>number</code>                                             | Quality of the generated image, from 0.0 (lowest) to 1.0 (highest). Defaults to 1.0.                                                                                             |
| **`headers`**   | <code><a href="#record">Record</a>&lt;string, string&gt;</code> | HTTP headers to include when fetching remote video URIs. Only applicable for remote URLs.                                                                                        |


### Type Aliases


#### Record

Construct a type with a set of properties K of type T

<code>{ [P in K]: T; }</code>

</docgen-api>

## Credits

This was inspired from (Expo SDK)[https://docs.expo.dev/versions/latest/sdk/video-thumbnails/]
