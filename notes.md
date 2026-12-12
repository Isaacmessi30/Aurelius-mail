# Aurelius Mail

Native SwiftUI temp-mail client for the user's own Cloudflare Worker.

## Backend (do not change)
- API host: `mail.aureliushosting.com` (approved domain). Alt: `mail.masterskully10.workers.dev` (unused).
- Mail domain: `aureliushosting.com`. App must display the address returned by the server.
- Endpoints: GET /api/generate, GET /api/messages?email=, GET /api/messages/{id}?email=,
  GET /api/verify?email=, DELETE /api/delete?email=.
- Expiry 7200s, verification links 1800s, max 20 messages per inbox.
- No auth, no accounts, no secrets in the app.

## Files
- App.swift: @main, injects InboxViewModel, forces `.preferredColorScheme(.dark)`, tint gold.
- ContentView.swift: TabView (Inbox, Settings), scenePhase start/stop polling.
- Email.swift: MailMessage (lenient Decodable, display + fallbackText helpers), VerifyInfo.
- APIService.swift: MailAPI async wrapper + response envelopes, APIError.
- InboxViewModel.swift: @Observable @MainActor state, persistence (UserDefaults: aurelius.*),
  polling task (default 10s, options 10/15/30/60), expiry, generate/refresh/delete.
- HomeView.swift: hero address card (glass buttons), inbox list, empty/error/expired states.
- EmailDetailView.swift: header, verification code/link cards, HTML/Text toggle, copy menu.
- SettingsView.swift: inbox, refresh, backend, about sections.
- HTMLView.swift: WKWebView (JS off, non-persistent, external links only), contentSize KVO height.
- Theme.swift: gold accent, card surfaces, Clipboard, AvatarView, InfoBadge, FeatureRow.

## Decisions
- Dark-only UI, warm gold accent (`Theme.accent`), Liquid Glass buttons on the address card.
- Verification falls back to the inbox-level /api/verify result when a message lacks a code.
- No per-message delete endpoint exists, so only whole-inbox deletion is offered.

## Environment note
`run` fails with "No signing certificate. Import one from SideStore or AltStore in Settings."
so the app builds but cannot be launched/screenshotted until signing is set up.
