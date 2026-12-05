# jax_clicky plan

Fork of farzaa/clicky (MIT). Goal: personal Clicky with no subscriptions.
Only paid pieces: Claude API + ElevenLabs. Decided 2026-12-05.

## Decisions (locked)
- Language: Swift fork (not a Jax Voice / Tauri rewrite).
- Brain (2026-12-05): **Max plan via a persistent Claude Code session** (`claude -p --input-format stream-json`), default. **Direct Claude API** as an optional toggle / rate-limit fallback (key in Keychain).
- Voice in: local Whisper via WhisperKit. Apple Speech (in repo, now the default) is the fallback.
- Voice out: **toggle**. macOS voices default ($0), ElevenLabs optional (key in Keychain).
- v1 scope: original parity (hotkey, screen + voice, spoken answer, cursor pointing).
- Goal: $0 beyond the Max plan in the default configuration.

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

## Stage 2: Max-plan brain + toggles
- [ ] `ClaudeCodeSession.swift`: one long-running `claude` Process (absolute path, arg array, never a shell).
      Flags (tested 2026-12-05, Claude Code 2.1.332): `-p --input-format stream-json --output-format stream-json --verbose --include-partial-messages --tools "" --strict-mcp-config --setting-sources "" --no-session-persistence --model <sonnet|opus> --effort low --system-prompt <clicky prompt>`.
      Do NOT use `--bare` (refuses OAuth, so no Max).
- [ ] Parse `stream_event` text_delta for streaming; `result` ends a turn. Restart session every 10 exchanges.
- [ ] Resolve and validate the `claude` binary path once (GUI apps have no shell PATH). Clear error if missing / logged out.
- [ ] Brain toggle in panel: Max (Claude Code) | API. API path: direct HTTPS to api.anthropic.com, key from Keychain, model allowlist, `max_tokens` caps.
- [ ] Voice toggle: macOS `AVSpeechSynthesizer` (default) | ElevenLabs (key in Keychain, voice ID validated `^[A-Za-z0-9]+$`).
- [ ] Update API-path default models to `claude-sonnet-5-5` / `claude-opus-5-5`.
- [ ] Remove dead code: OpenAIAPI.swift, OpenAIAudioTranscriptionProvider.swift, ElementLocationDetector.swift.
- [ ] Security re-sweep + regression check after each change.
- [ ] Done when: hotkey question gets a spoken answer on Max with zero API calls (verify with `nettop`).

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
