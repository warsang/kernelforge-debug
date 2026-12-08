# kernelforge-debug
Fake WinDbg + debugger UI + Ghidra decompiler for KernelForge.

- `@kernelforge/windbg-web` - kd> engine: dt/!process/lm/r/bp over live ntsim state - MIT
- `@kernelforge/debugger-ui` - track-agnostic shell (disasm/registers/memory/stack/bp, F5/F10) over DebugSession contract; Monaco - MIT
- `@kernelforge/ghidra-decompiler` - Ghidra wasm wrapper (pyre pipeline) - Apache-2.0

```bash
npm install @kernelforge/windbg-web @kernelforge/debugger-ui
```

Ghidra wasm vendoring: `npm run vendor:ghidra` (tools/build-ghidra-wasm.mjs) -> `apps/web/public/vendor/ghidra/` (untracked).

By the author of [Merovea Cyber](https://cyber.merovea.tech) — automated
penetration testing with proof.
