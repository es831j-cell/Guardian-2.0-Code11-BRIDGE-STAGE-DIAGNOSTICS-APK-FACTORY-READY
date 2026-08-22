LUMI GUARDIAN 2.0 / CODE 11
Bridge Stage Diagnostics

PURPOSE
This is the standalone Guardian update required by Lumi Code 307.
Lumi's latest diagnostics reported:
  state=GUARDIAN_UPDATE_REQUIRED
  guardian=10

BUILD
1. Import this ZIP into APK Factory.
2. Build it normally. The root assembleDebug task builds ONLY Guardian.
3. Install the resulting Guardian APK over the existing Guardian app.
4. Open Guardian once and confirm version/code if shown.
5. Return to Lumi Code 307 and ask: "Is maintenance bridge up?"
6. Export diagnostics after the test.

EXPECTED
Guardian versionName: 2.0-bridge-stage-diagnostics
Guardian versionCode: 11
Package: com.distressedelk.lumi.guardian

IMPORTANT
This package contains the existing Lumi/Guardian signing keystore because Android
must accept this as an update to the already-installed Guardian app.
