# Research and decisions (draft)

| Decision | Rationale | Validation still needed |
|---|---|---|
| Go modular monolith | fewer deployment surfaces, simple concurrency | pin toolchain and dependencies |
| React/TS/Tailwind | unified responsive interface | choose supported browser target and lock versions |
| Jellyfin first | existing playback negotiation avoids duplicate engine | supported APIs, scoped credentials, HLS segment/range behavior |
| Plex second | provider isolation | confirm supported auth and playback flows; no reverse-engineered DRM |
| Selkies optional | existing general-purpose remote apps | supported container version, auth, isolation, limits |
| FFmpeg/NVENC via provider | avoid redundant transcoding | P40/driver and resource contention lab check |
| SQLite | low operational overhead | migration, concurrent session access, backup |
| OIDC | reuse existing identity platform | issuer/audience/PKCE/state/nonce and proxy validation |
| Private access initially | reduce exposure | access and threat model before public deployment |

Use primary docs: https://github.com/github/spec-kit, https://api.jellyfin.org/, https://docs.linuxserver.io/selkies/, https://developer.mozilla.org/en-US/docs/Web/API/Media_Capabilities_API, https://developer.nvidia.com/video-encode-and-decode-gpu-support-matrix-new. Record actual versions/links and test evidence during approved research. No in-Drive compatibility claim or bypass research.
