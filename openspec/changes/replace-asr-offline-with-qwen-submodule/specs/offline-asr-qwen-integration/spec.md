## ADDED Requirements

### Requirement: Offline ASR is pinned to an independent repository

The platform SHALL resolve the `asr_offline/` build context from a pinned `asr_nvidia` Git submodule.

#### Scenario: Platform release build

- **WHEN** the ASR submodule is missing, at a different commit, or has modified image inputs
- **THEN** the build verification rejects the release inputs

### Requirement: Qwen preserves the platform-facing ASR contract

The operator SHALL retain the existing ASR routes, media form, result format, and platform runtime interfaces when Qwen is enabled.

#### Scenario: A standard course requests transcription

- **WHEN** Qwen is enabled and the request requires neither word timestamps nor enabled hotwords
- **THEN** the operator transcribes through the Qwen pipeline and returns the existing response schema

#### Scenario: A request requires word timestamps or enabled hotwords

- **WHEN** a request requires a capability provided by the legacy implementation
- **THEN** the operator processes the request through the legacy ASR path
