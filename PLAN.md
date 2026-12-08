# Plan

- [ ] Remove the "Install Provisioning Profile" step from `.github/workflows/macos-release.yml`.
- [ ] Remove the `provisioningProfiles` dictionary from `Jiraiya/Jiraiya/ExportOptions.plist` while keeping `signingStyle` set to `manual`.
- [ ] Remove both `PROVISIONING_PROFILE_SPECIFIER[sdk=macosx*]` settings from `Jiraiya/Jiraiya.xcodeproj/project.pbxproj`.
- [ ] Tag a release and verify that archiving, export, and notarization succeed without a provisioning profile.
- [ ] Verify that the app launches from the release DMG.
- [ ] Verify that Sparkle updates the previous version.
- [ ] Delete the `JIRAIYA_PROVISIONING_PROFILE` GitHub secret after the release checks pass.
- [ ] Optionally delete the Jiraiya provisioning profile in the Apple Developer portal.
- [ ] Optionally migrate to the shared `macos-releases/templates/release.yml` with secrets synced from `macos-secrets`.
