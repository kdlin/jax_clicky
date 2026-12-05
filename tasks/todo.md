# jax_clicky plan

Fork of farzaa/clicky (MIT). Goal: personal Clicky with no subscriptions.
Only paid pieces: Claude API + ElevenLabs. Decided 2026-12-05.

## Decisions (locked)
- Language: Swift fork (not a Jax Voice / Tauri rewrite).
- Voice in: local Whisper via WhisperKit. Apple Speech (already in repo) is the fallback.
- Voice out: ElevenLabs (`eleven_flash_v2_5`, as upstream).
- Keys: Anthropic + ElevenLabs keys in macOS Keychain. No Cloudflare Worker.
- v1 scope: original parity (hotkey, screen + voice, spoken answer, cursor pointing).

## Rules
- Never run `xcodebuild` from the terminal. It resets TCC permissions. Build with Cmd+R in Xcode.
- Repo is PUBLIC. No keys in code, Info.plist, or committed files. Keychain only.
- Keep `LICENSE` and credit upstream in README.
- Commit as Kendrick, logical steps, land via PRs.

## Stage 0: Prereqs (Kendrick)
- [ ] Install Xcode from the App Store (~15 GB). Open it once to finish setup.
- [ ] Anthropic API key with a monthly spend limit (console.anthropic.com).
- [ ] ElevenLabs API key + pick a voice ID.

## Stage 1: Stock build
- [ ] Open `leanring-buddy.xcodeproj`, set signing team, Cmd+R.
- [ ] Done when: menu bar icon appears and the app asks for mic / screen / accessibility.

## Stage 2: Remove the Worker, keys in Keychain
- [ ] Add a Keychain helper + a key-entry field in the panel.
- [ ] `ClaudeAPI.swift`: call `api.anthropic.com/v1/messages` directly (x-api-key, anthropic-version headers).
- [ ] `ElevenLabsTTSClient.swift`: call ElevenLabs directly.
- [ ] Update default models: `claude-sonnet-4-6` -> `claude-sonnet-5-5`, Opus toggle -> `claude-opus-5-5` (ClaudeAPI.swift:17, CompanionManager.swift:111, CompanionPanelView.swift:610-611).
- [ ] Set `VoiceTranscriptionProvider` = Apple Speech for now.
- [ ] Done when: hotkey question gets a spoken answer with zero Worker calls.

## Stage 3: Privacy cleanup (security baseline, branch fix/security-baseline, 2026-12-05)
- [x] Remove PostHog + onboarding email form (FormSpark).
- [x] Remove Cloudflare Worker (open proxy).
- [x] Prompt-injection rules in both system prompts.
- [x] Remove Sparkle, appcast.xml, upstream release script.
- [x] Drop unused camera entitlement.
- [x] Stop auto-registering as a login item.
- [ ] Onboarding video streams from stream.mux.com (CompanionManager.swift ~783). Low risk; decide keep or remove.
- [ ] Dead code: OpenAIAPI.swift, OpenAIAudioTranscriptionProvider.swift, ElementLocationDetector.swift. Remove in stage 2 cleanup.
- [ ] Done when: no network calls except Anthropic + ElevenLabs (verify at runtime with `nettop` after stage 2).

## Stage 4: WhisperKit provider
- [ ] Add WhisperKit via Swift Package Manager.
- [ ] New `WhisperKitTranscriptionProvider.swift` implementing `BuddyTranscriptionProvider`.
- [ ] Start with `base.en`; try `small.en` if accuracy is weak.
- [ ] Done when: transcription works with Wi-Fi off.

## Stage 5: Parity check
- [ ] 5 real questions, incl. "where do I load Plini in Logic".
- [ ] Done when: all 5 get correct answers and the cursor points at the right element.

## Verification limits
- Command Line Tools cannot expand SwiftUI macros, so view files and the app entry file are only syntax-checked. First Xcode build (stage 1) is the real compile check for all of the above.

## Open questions (check, don't guess)
- How `[POINT:x,y:label:screenN]` coordinates map on a scaled Retina display.
- Whether ElevenLabs free tier covers daily use.
