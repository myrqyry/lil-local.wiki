# Troubleshooting

- Load cancelled or blocked: close/retire the previous covered session; inspect the visible error. If a rejected retirement blocks new loads, reload the page as documented.
- Backend unexpectedly unavailable: distinguish requested and resolved backends and consult the model-specific runtime contract. WebGL is not WebGPU.
- Storage full: inspect the named namespaces and remove only unwanted exact models. Origin quota estimates include other browser data.
- Inference output wrong or absent: use a known small fixture and check actual returned output. A manifest, compile success or selectable backend is not qualification.
- Large models may exceed device memory or storage. No universal speed, memory-reclamation or model-compatibility guarantee.

When reporting a problem, include version, platform, OBS/browser version if relevant, the feature used, and reproducible steps. Redact account identifiers, tokens, private file paths and signed URLs from logs.

[Report an issue](https://github.com/myrqyry/lil-local/issues)

---

Documented against [public source 7d68dfb](https://github.com/myrqyry/lil-local/tree/7d68dfb2ac74070a214312e3795e76136a298327) (checked 2026-12-12). For current build requirements, consult the [repository README](https://github.com/myrqyry/lil-local/blob/master/README.md).
