# IPA structure notes

Initial archive inspection indicated the package contains:
- `Unrot.app` bundle
- `DeviceActivityExtension.appex`
- `Assets.car`
- `_CodeSignature`
- plist and JSON resources

These observations are preliminary. Detailed inspection should be performed on individual files, without patching payment or entitlement checks.

## Prototype direction
Consider Apple's public frameworks:
- FamilyControls
- ManagedSettings
- DeviceActivity

