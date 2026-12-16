# Changelog @botonic/react

## [Next release] - yyyy-mm-dd

### Added

### Changed

### Fixed

## [0.58.1] - 2026-12-16

### Fixed

- [PR-3310](https://github.com/hubtype/botonic/pull/3310): Normalize `session.user.country` to uppercase (ISO 3166-1 alpha-2) when loading the session, updating the user, and before sending messages to the backend.

## [0.58.0] - 2026-11-10

### Added

- [PR-3300](https://github.com/hubtype/botonic/pull/3300): Create new component to show `update_variables` event.
- [PR-3306](https://github.com/hubtype/botonic/pull/3306): Webchat renders optional `caption` text below image, video, audio, and document messages.

## [0.57.0] - 2026-10-05

### Added

- [PR-3293](https://github.com/hubtype/botonic/pull/3293): Create new component to show `conditional_contact_reasons` event.

## [0.56.0] - 2026-09-22

### Added

- [PR-3268](https://github.com/hubtype/botonic/pull/3268): Add support for `REQUEST_CONTACT_INFO` button in WhatsApp templates.
- [PR-3269](https://github.com/hubtype/botonic/pull/3269): Add `WhatsappRequestContactInfo` component for WhatsApp session interactive `request_contact_info` messages.
- [PR-3282](https://github.com/hubtype/botonic/pull/3282): Update AI agent preview event component with doNothing info.

## [0.55.0] - 2026-08-14

### Added

- [PR-3261](https://github.com/hubtype/botonic/pull/3261): Rehydrate truncated AI agent debug events via `getMessageById`.

### Changed

- [PR-3258](https://github.com/hubtype/botonic/pull/3258): Remove system debug trace for knowledge base event. 

### Fixed
- [PR-3264](https://github.com/hubtype/botonic/pull/3264): Avoid sending too much typing on/off events

## [0.53.0] - 2026-07-23

### Added

- [PR-3251](https://github.com/hubtype/botonic/pull/3251): Add support to whatsapp template with flow action buttons.

## [0.52.0] - 2026-07-14

### Added

- [PR-3245](https://github.com/hubtype/botonic/pull/3245): Refactor webview params to accept only an object of type `Record<string, string>`

## [0.51.0] - 2026-06-29

### Added

- [PR-3237](https://github.com/hubtype/botonic/pull/3237): Update custom conditional event for preview webchat.

## [0.49.0] - 2026-05-28

### Added

- [PR-3216](https://github.com/hubtype/botonic/pull/3216): Add new event in system debug trace for AI Agent Router.

## [0.46.0] - 2026-03-17

### Added

- [PR-3179](https://github.com/hubtype/botonic/pull/3179): Custom Rating component send payload with a text of rating in referral attribute.
- [PR-3180](https://github.com/hubtype/botonic/pull/3180): AI agent debug trace: tool results/arguments, retrieve_knowledge vs other tools, “See details” button, preview utils to be used by flow builder modal

## [0.44.1] - 2026-02-03

### Fixed

- [PR-3155](https://github.com/hubtype/botonic/pull/3155): Fixes locale normalization to handle numeric UN M.49 region codes

## [0.44.0] - 2026-01-29

### Added

- [PR-3150](https://github.com/hubtype/botonic/pull/3150): Add displayName in message components that need to be identified in the multichannel.

## [0.43.1] - 2026-01-15

### Added

- [PR-3145](https://github.com/hubtype/botonic/pull/3145): Add video header support for WhatsApp template

## [0.43.0] - 2026-01-13

### Added

- [PR-3140](https://github.com/hubtype/botonic/pull/3140): Whatsapp Interactive Media Carousel can use buttons as quick replies.

### Changed

- [PR-3134](https://github.com/hubtype/botonic/pull/3134): Update WhatsappTemplate message with header, body, footer and buttons.

## [0.42.1] - 2026-01-08

### Changed

- [PR-3139](https://github.com/hubtype/botonic/pull/3139): Treat Instagram as Facebook in Multichannel

## [0.42.0] - 2025-11-25

### Added

- [PR-3127](https://github.com/hubtype/botonic/pull/3127): Added new system events in webchat preview.
- [PR-3128](https://github.com/hubtype/botonic/pull/3128): Add new message Whatsapp Interactive Media Carousel.

## [0.41.0] - 2025-11-11

### Added

- [PR-3111](https://github.com/hubtype/botonic/pull/3111): Render system debug trace events in webchat preview.

## [0.40.1] - 2025-10-20

### Added

- Export `ClientSession` type at package level.

## [0.39.0] - 2025-09-03

### Changed

- [PR-3095](https://github.com/hubtype/botonic/pull/3095): Add webviews in DevApp to resolve webviews from flow builder.

## [0.38.0] - 2025-08-20

### Added

- [PR-3079](https://github.com/hubtype/botonic/pull/3079): Create updateCustomMessageJSON function in WebchatContext to keep state in custom messages.

## [0.37.1] - 2025-08-06

### Added

- [PR-3074](https://github.com/hubtype/botonic/pull/3074/files): Update Whatsapp CTA URL to accept image, video or document in header.
- [PR-3077](https://github.com/hubtype/botonic/pull/3077): Input panel buttons no need enable attribute to be used.
- [PR-3078](https://github.com/hubtype/botonic/pull/3078): Multichannel change buttons for replies when a text in facebook has more than 3 buttons.

## [0.37.0] - 2025-07-22

### Added

- [PR-3066](https://github.com/hubtype/botonic/pull/3066): Add CustomRatingMessage.

## [0.36.5] - 2025-07-14

### Changed

- [PR-3061](https://github.com/hubtype/botonic/pull/3061): Export everything from src/contexts.tsx file.

## [0.36.4] - 2025-06-30

### Fixed

- [PR-3051](https://github.com/hubtype/botonic/pull/3051): Fix carousel buttons position.

## [0.36.3] - 2025-06-30

### Added

- [PR-3050](https://github.com/hubtype/botonic/pull/3050): Set the default target in bot links to `_self` in iOS/Android webviews.

## [0.36.0] - 2025-06-18

### Added

### Changed

- [PR-3031](https://github.com/hubtype/botonic/pull/3031): Webview get session from backend using new api endpoint.
- [PR-3038](https://github.com/hubtype/botonic/pull/3038): Avoid render webview before fetch session, update WebchatRequestContext with get functions.

## [0.35.0] - 2025-05-06

### Changed

- [PR-3003](https://github.com/hubtype/botonic/pull/3003): ReactBot class with typescript
- [PR-2991](https://github.com/hubtype/botonic/pull/2991): Create Provider WebchatTheme with typescript and add a default theme
- [PR-2995](https://github.com/hubtype/botonic/pull/2995): Add Button style in WebchatTheme
- [PR-2996](https://github.com/hubtype/botonic/pull/2996): ButtonDisabler in typescript

## [0.34.1] - 2025-04-03

### Fixed

- [PR-3002](https://github.com/hubtype/botonic/pull/3002): Fix close webview in default HeaderWebview

## [0.32.0] - 2025-02-18

### Changed

- Refactor components used to render a [webview inside the webchat](https://github.com/hubtype/botonic/pull/2976)
- When channel is not a webchat [Multichannel Carousel](https://github.com/hubtype/botonic/pull/2979) displays an image followed by a text with buttons for each element.

## [0.31.0] - 2025-01-22

### Changed

- Upgrade to [react 18](https://github.com/hubtype/botonic/pull/2939)
- [WebchatApp](https://github.com/hubtype/botonic/pull/2945) with typescript
- [Webchat](https://github.com/hubtype/botonic/pull/2947) component with typescript
- [Header](https://github.com/hubtype/botonic/pull/2949) component with typescript
- Fix [types and tests](https://github.com/hubtype/botonic/pull/2950)
- [WebchatReplies and Reply](https://github.com/hubtype/botonic/pull/2952) with typescript
