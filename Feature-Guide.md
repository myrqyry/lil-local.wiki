# Feature guide

### Run local text generation
The browser playground integrates pinned Gemma 4 E2B/E4B text paths. The documented full E2B model also passed real image/WAV input tests; the smaller optimized exports are text-only. These are separate model artifacts and input contracts. Use New chat for a fresh conversation and check the returned session evidence. Missing native speed metrics are unavailable, not zero-speed results.

### Explore live vision
Live Vision supports opt-in camera/still-image workflows with MediaPipe processors and pinned Depth Anything V2 Small. Explicitly choose the model, enable input when appropriate and check actual output. The Q8/WASM depth path is browser-qualified, while FP16/WebGPU remains separately unqualified. Interactive still-image masks are not verified real-time trackers.

### Inspect local model storage
Open **Storage · inspect** to inspect Cache Storage model library, OPFS and Transformers cache namespaces. These totals are not RAM or VRAM. Remove only explicitly selected entries; ambiguous legacy entries are protected from scoped removal. Deleting weights can require another download. The app does not automatically evict cached models.

### Understand execution evidence
Workers, direct managed runtimes and dedicated pipelines have separate lifecycles. A worker error is surfaced rather than silently retried on a different thread or remote service. Covered generic/Gemma/Pix2Pix/D1 sessions share a page-local residency lease; this is not cross-tab VRAM management. Review per-model evidence before relying on a package in another application.

## Detailed references

- [README](https://github.com/myrqyry/lil-local/blob/7d68dfb2ac74070a214312e3795e76136a298327/README.md)
- [local execution](https://github.com/myrqyry/lil-local/blob/7d68dfb2ac74070a214312e3795e76136a298327/docs/local-execution.md)
- [README](https://github.com/myrqyry/lil-local/blob/7d68dfb2ac74070a214312e3795e76136a298327/docs/README.md)
- [package revision policy](https://github.com/myrqyry/lil-local/blob/7d68dfb2ac74070a214312e3795e76136a298327/docs/package-revision-policy.md)
- [2026 11 08 gemma4 browser integration](https://github.com/myrqyry/lil-local/blob/7d68dfb2ac74070a214312e3795e76136a298327/docs/verification/2026-11-08-gemma4-browser-integration.md)
- [README](https://github.com/myrqyry/lil-local/blob/7d68dfb2ac74070a214312e3795e76136a298327/packages/retrieval-mediapipe/README.md)

---

Documented against [public source 7d68dfb](https://github.com/myrqyry/lil-local/tree/7d68dfb2ac74070a214312e3795e76136a298327) (checked 2026-12-12). For current build requirements, consult the [repository README](https://github.com/myrqyry/lil-local/blob/master/README.md).
