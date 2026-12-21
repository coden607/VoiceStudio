# Vercel static landing page

VoiceStudio is a local-first desktop/mobile app (Python backend with torch,
Electron shell). It has no Vercel-deployable web entrypoint, and importing the
repo root into Vercel as a Python project fails with
`PYTHON_ENTRYPOINT_NOT_FOUND`.

The `fdroid` Vercel project therefore serves only this static landing page,
which honestly states the app is not hosted and links to the source, releases,
and the publisher F-Droid repository.

Vercel project settings for that deployment:

- Framework preset: Other (`framework: null`)
- Root directory: `deploy/vercel`
- Build command: none (static files served as-is)
- Output directory: default (the root directory itself)
