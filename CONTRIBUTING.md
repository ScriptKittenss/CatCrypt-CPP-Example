# Contributing to the CatCrypt C++ SDK

Thanks for helping! CatCrypt (https://catcrypt.cv) is a login, licensing and
HWID-lock backend for software. This repo is the official C++ SDK example.
First-time contributors are welcome — start with a `good first issue`.

## Quick start

Clone the repo, open `CatCrypt-CPP.sln` in Visual Studio, build x64/Release. Header-only SDK, WinHTTP only, zero external dependencies.

You need a free CatCrypt account/app to test against:
https://catcrypt.cv — the free plan (3 apps) is enough for SDK work.

## Before you open a PR

1. Comment on the issue first so two people don't build the same thing.
2. Keep the PR small — one fix or feature per PR.
3. Test against a real app and say what you clicked/ran.
4. Describe what changed in your own words. Screenshots help for UI changes.
5. If you used AI tools, say so in the PR — that's fine here, just make
   sure you understand and tested the change yourself.

## Good first contributions

- Examples: register flow, redeem-a-key flow, heartbeat/validate loop
- Docs: troubleshooting, FAQ, setup guides for your OS/IDE
- Error messages: clearer text when login/validate fails
- Tests for helpers that don't need the network

## Questions

Open a Discussion or ask in our Discord: https://discord.gg/2v9F7bp94F

By contributing you agree your work is licensed under the MIT License.
