# Expo Fingerprint Mismatch Reproducer

This is a minimal reproduction repository demonstrating an issue where `@expo/fingerprint` library produces different hashes than the `runtimeVersion` set by EAS Build when using `runtimeVersion: { policy: 'fingerprint' }`.

## The Issue

When using EAS Workflows with the fingerprint/repack pattern:

- **Expected**: `createProjectHashAsync()` from `@expo/fingerprint` should produce the same hash as the build's `runtimeVersion` (when using `policy: 'fingerprint'`)
- **Actual**: The hashes are completely different, making it impossible to use `get-build` to find matching builds for repack

### Impact

This breaks the recommended EAS Workflow pattern for conditional native builds:

1. Calculate fingerprint in workflow
2. Check if a build exists with matching `runtimeVersion`
3. If exists, repack with new JS bundle (OTA update)
4. If not, trigger new native build

Since the calculated fingerprint never matches any build's `runtimeVersion`, the workflow always triggers new native builds even when only JS changed.

## Evidence

From our production workflow runs:

| Platform | Workflow Fingerprint | Build runtimeVersion |
|----------|---------------------|---------------------|
| iOS | `80cc9f3a55a567e408a446d9f4394866a8e98041` | `661d5a207868563e1ccaf342bdb4ae9c571d2ddd` |
| Android | `02847c0a0051c76c80907ce72309bfb07e42674a` | `3f1c0e81b28d5bed14a8bf82465f9e012ca3a9a4` |

## Environment

- Expo SDK: 53
- EAS CLI: 18.x
- Node: 20.x
- `@expo/fingerprint`: (bundled with Expo SDK)

## Reproduction Steps

1. Clone this repository
2. Run `npm install`
3. Run the EAS workflow:
   ```bash
   eas workflow:run fingerprint-test.yml --ref main
   ```
4. Check the workflow output - compare the "Calculated fingerprint" with the "Build runtimeVersion"

## Configuration

This reproducer uses minimal configuration:

### app.json
```json
{
  "expo": {
    "runtimeVersion": { "policy": "fingerprint" },
    ...
  }
}
```

### fingerprint.config.js
```js
const { SourceSkips } = require('@expo/fingerprint');
module.exports = {
  sourceSkips: SourceSkips.ExpoConfigVersions | SourceSkips.ExpoConfigRuntimeVersionIfString,
};
```

## Expected Behavior

The hash from calculating the fingerprint in a workflow job:
```bash
npx expo-env-info @expo/fingerprint fingerprint:generate --platform ios --json | jq -r '.hash'
```

Should match the iOS build's `runtimeVersion` output.

## Actual Behavior

Completely different hashes are produced, even with:
- Same Node version
- Same Expo SDK version
- `fingerprint.config.js` with recommended `SourceSkips`

## Possible Causes

1. **Environment differences**: Build workers may have different system dependencies that affect fingerprint
2. **Timing**: Config evaluation may happen at different phases
3. **Node modules**: `node_modules` state may differ between fingerprint calculation and build
4. **Expo autolinking**: Native module resolution may differ

## Related Issues

- https://github.com/expo/eas-cli/issues/3100
- https://github.com/expo/expo-github-action/issues/286

## Workarounds Attempted

1. Using `fingerprint.config.js` with `SourceSkips` - did not resolve
2. Using EAS CLI's built-in fingerprint job - did not resolve
3. Matching Node versions between jobs - did not resolve
