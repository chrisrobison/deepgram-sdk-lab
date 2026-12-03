# Deepgram SDK Lab

An independent, unofficial project exploring a specification-driven platform for language-native Deepgram SDKs. The goal is a practical Swift SDK, followed by PHP, backed by pinned API specifications, shared contracts, and explicit feature parity. Deepgram does not maintain or endorse this repository.

**Current state:** Both SDKs have experimental REST and Listen v1/v2 clients. Swift also has experimental Speak v1 streaming and a Voice Agent handshake client, plus a microphone CLI. Swift and PHP offline tests pass in CI; credential-backed behavior is unverified, so no feature is claimed as supported yet. See [progress](docs/progress/phase-3.md) and [research](docs/research.md).

> Known limitations are listed in the [Limitations](#limitations) section below.

## Status and verification

- **Status:** experimental. Independent and unofficial; not affiliated with, endorsed by or supported by Deepgram.
- **Source review:** the scope and "experimental" labels in this README, `docs/staff-review.md` and the parity table were reviewed against the source on 2026-12-02 and are consistent.
- **Not verified against the live Deepgram service.** No capability has been exercised with real credentials; all capabilities are experimental or planned.
- **Run locally (PHP 8.2.35, Python 3.11.2, no Swift toolchain):** spec validation, parity check, generated-code drift check, the PHP offline contract suite and the two Python loopback contract tests all passed (details under [Tests](#tests)).
- **Not run:** the Swift tests and Swift build (no Swift toolchain was available), and any live tests (they need an API key). CI results were not checked.
- No version tag, SwiftPM tag install or Packagist package has been published.

## Try it

Swift, from `sdks/swift`:

```sh
swift build
DEEPGRAM_API_KEY=... swift run deepgram-cli transcribe ./audio.wav
DEEPGRAM_API_KEY=... swift run deepgram-cli flux
DEEPGRAM_API_KEY=... swift run deepgram-voice-playground # macOS SwiftUI demo
```

PHP, from `sdks/php`:

```sh
composer install
DEEPGRAM_API_KEY=... php examples/transcribe.php ./audio.wav
php tests/run.php
```

For the platform tooling, install PyYAML (`python3 -m pip install PyYAML`), then run:

```sh
./tools/validate-spec
./tools/parity --check
./tools/check-generated
```

The pinned [OpenAPI and AsyncAPI snapshot](specs/README.md) is checked locally. `./tools/update-spec <full-commit-sha>` is the explicit update path.

The [voice playground](sdks/swift/Examples/VoicePlayground/VoicePlayground.swift) shows connection state, microphone level, transcript, turn events, request ID, errors, and an approximate arrival-lag metric. macOS must grant microphone access to the launching app. The lag estimate compares wall time since connection with the server audio window and is not an end-to-end latency measurement.

The repository root also contains SwiftPM and Composer manifests, so consumers can depend on its Git URL during development. No version tag or registry package has been published yet. See the [release dry run](docs/releasing.md) and [staff review](docs/staff-review.md) for the remaining verification work.

## Feature parity

Statuses describe this project, not official Deepgram SDKs. [Definitions](parity/README.md).

<!-- parity:start -->
| Capability | Swift | PHP |
| --- | --- | --- |
| Prerecorded transcription | experimental | experimental |
| Listen v1 realtime | experimental | experimental |
| Listen v2 / Flux | experimental | experimental |
| Text-to-Speech REST v1 | experimental | experimental |
| Text-to-Speech streaming v1 | experimental | planned |
| Flux Text-to-Speech v2 | planned | planned |
| Voice Agent | experimental | planned |
<!-- parity:end -->

## Architecture

```mermaid
flowchart LR
  A[Deepgram public OpenAPI and AsyncAPI] --> B[Pinned snapshot]
  B --> C[Generated wire models and endpoint metadata]
  C --> D[Swift native runtime]
  C --> E[PHP native runtime]
  F[Shared contract fixtures] --> D
  F --> E
```

Detailed data flow (pinned snapshot, generators, handwritten runtimes and shared fixtures):

```mermaid
flowchart LR
  A[Deepgram OpenAPI + AsyncAPI] --> B[Pinned snapshot + SHA-256]
  B --> C[Python generators]
  C --> D[Swift Generated models]
  C --> E[PHP Generated models]
  F[Handwritten Swift runtime] --> G[Swift SDK]
  D --> G
  H[Handwritten PHP runtime] --> I[PHP SDK]
  E --> I
  J[Shared fixtures + parity.yaml] --> G
  J --> I
```

Generated models are owned by `./tools/generate swift|php|all`. Authentication, HTTP and WebSocket lifecycle, retry, streaming, and developer-facing APIs belong to handwritten language-native code. See [architecture](ARCHITECTURE.md).

Minimal Swift API:

```swift
let deepgram = Deepgram(apiKey: apiKey)
let result = try await deepgram.listen.transcribe(file: audioURL, contentType: "audio/wav")
print(result.results.channels.first?.alternatives?.first?.transcript ?? "")
```

Minimal PHP API:

```php
$deepgram = new DeepgramSdkLab\Client(getenv('DEEPGRAM_API_KEY'));
$result = $deepgram->listen->transcribeFile('audio.wav', 'audio/wav');
echo $result->results->channels[0]->alternatives[0]->transcript;
```

## Quick start

Only the PHP and Python tooling commands below were run (PHP 8.2.35, Python 3.11.2, Composer 2.8.8). The Swift commands in "Try it" and every command that needs `DEEPGRAM_API_KEY` are untested by this review.

```sh
python3 tools/validate-spec            # both specs valid, SHA-256 matches specs/source.json
python3 tools/parity --check           # "parity table is current"
cd sdks/php && composer install        # installs 13 packages; needed only for the WebSocket contract test
cd ../.. && php sdks/php/tests/run.php # "PHP offline contracts passed"
```

`tools/parity` needs PyYAML; PyYAML 6.0.3 was already installed on the system used here.

## Tests

```sh
php sdks/php/tests/run.php            # offline PHP contracts, fake transport/socket: passed
python3 tests/contract/http_upload.py # PHP cURL file upload against a local 127.0.0.1 server: passed
python3 tests/contract/ws_php.py      # PHP WebSocket handshake against a local 127.0.0.1 server: passed (run after composer install)
./tools/check-generated               # regenerates Swift/PHP models, then git diff; "generated code is current"
cd sdks/swift && swift test           # NOT RUN: no Swift toolchain here
```

Notes from the run: `tools/check-generated` rewrites the files under the `Generated` directories before diffing them; here it left the working tree clean. The Swift suite has 15 test functions, 3 of which are gated behind `DEEPGRAM_LIVE_TESTS`. The Swift tests and CI were not executed by this review.

## Limitations

- Independent and unofficial; not affiliated with, endorsed by or supported by Deepgram.
- No capability is verified against the live service; all are experimental or planned.
- PHP lacks Speak streaming and Voice Agent; Flux TTS v2 is planned in both languages.
- The Swift Voice Agent is a handshake client only.
- No version tag, SwiftPM tag install or Packagist package has been published.
- Swift tests and CI were not executed by this review.
- The generators cover only the schema closure needed by the implemented capabilities, not the whole specification.

## Looking for work

I’m [Christopher Robison](https://github.com/chrisrobison), and I’m exploring staff-level developer experience and SDK platform roles. If this work is useful, reach me through GitHub. This is a personal project and is not affiliated with Deepgram.

Original project code and prose are Apache 2.0 licensed. Vendored Deepgram specs are [CC BY 4.0](specs/README.md), with source attribution retained.
