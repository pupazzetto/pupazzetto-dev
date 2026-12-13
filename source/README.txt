Pupazzetto corresponding source for 3cae256f2534b39178737eabec5390ea77d8b5d9

pupazzetto-source.zip contains the application, licensed assets, native wrapper and build scripts. Install locked dependencies with npm ci.
Set PUPAZZETTO_TEST_BASE_PATH=/pupazzetto-dev and NEXT_PUBLIC_SOURCE_CODE_URL=https://pupazzetto.github.io/pupazzetto-dev/source/pupazzetto-source.zip before npm run export.
vendor/ includes CGAL, Eigen, Emscripten, occt-wasm v3.6.1 and its Open CASCADE submodule at 6e1fe656bf028bf0004482c389661587b269fc65.
The pinned native setup script also lists the Boost archive and verifies build input checksums. See LICENSE, THIRD_PARTY_NOTICES.md and npm-notices/ for notices.
