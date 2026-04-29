# wor-eas-repro

Minimal reproduction repository for an EAS Build issue where the iOS build fails early with:

`package.json does not exist in /Users/expo/workingdir/build/apps/mobile`

## Repo layout

This repo intentionally places the Expo app in a subdirectory:

```
.
├── package.json
└── apps
    └── mobile
        ├── App.tsx
        ├── app.json
        ├── eas.json
        └── package.json
```

## Repro steps (Expo GitHub App)

1. Push this repo to GitHub.
2. Create an Expo project and connect the GitHub repo.
3. In the Expo dashboard: Project → GitHub settings → set **Base directory** to `apps/mobile`.
4. Trigger a build using “Build from GitHub”:
   - Platform: iOS
   - Profile: `production`

## Notes

- This is intentionally minimal; it does not attempt to be a full runnable app locally.
- The failure happens before dependency install; the key is the folder layout and EAS project resolution.

