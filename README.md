# MathLab Pro

A standalone Android mathematics workbench. This repository is independent of the user's CAD projects.

## Current source features
- One-variable expression parser and evaluator.
- Elementary real-valued functions and constants.
- 2D sampled function plotting.
- Symbolic first-derivative generation for supported expression forms.
- Numerical definite-integral estimate, sign-change root candidates, and stationary-point candidates.

## Build locally
Requirements: JDK 17, Android SDK, Gradle 8.9.

```bash
gradle :app:testDebugUnitTest :app:assembleDebug
```

GitHub Actions runs unit tests and builds a debug APK. A successful CI run is required before treating an APK as verified.

See `docs/IMPLEMENTATION_STATUS.md` and `docs/MATHEMATICAL_SPEC.md` for scope and limitations.
