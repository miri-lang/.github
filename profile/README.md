# Miri: GPU-first programming language

**Miri is a general-purpose compiled language with GPU programming built in.** Website and documentation: [miri-lang.org](https://miri-lang.org).

Whole programs are written in Miri, and when part of one belongs on the GPU, that part is written in Miri too: same file, same compiler. Mark data `gpu`, loop over it with `forall`, and the compiler copies it to the GPU and back. The compiler refuses the mistakes it can prove before the program runs, manages memory with no garbage collector and no lifetime annotations, and reports every error in a form a coding agent can act on. CPU code compiles to a native executable through Cranelift; GPU code compiles to WebGPU shaders and runs on Apple GPUs through Metal and in browsers with WebGPU. There are no shader files, no FFI layer and no vendor toolchain.

```miri
gpu let a = [1.0, 2.0, 3.0, 4.0]
gpu let b = [5.0, 6.0, 7.0, 8.0]
gpu var dst = [0.0, 0.0, 0.0, 0.0]

forall i in 0..a.length()
    dst[i] = a[i] + b[i]

let result = dst   // copied back to the CPU by this assignment
println(f"{result[0]} {result[1]} {result[2]} {result[3]}")   // 6.0 8.0 10.0 12.0
```

**[▶ Run eight GPU demos live in your browser →](https://miri-lang.org/gpu-demos/)** — a gravitationally-lensed black hole, a traversable wormhole, a 147k-particle flow field, a fluid solver, and a neural net training on the GPU. Each one is a real Miri program compiled to WebGPU; the page runs the compiler's own output.

## Repositories

| Repository | What it is |
|---|---|
| **[miri](https://github.com/miri-lang/miri)** | The language and compiler — frontend, type checker, MIR, Cranelift and WGSL backends, standard library. |
| **[miri-lang.org](https://github.com/miri-lang/miri-lang.org)** | The website: documentation, the language and GPU guides, and the live demos. |
| **[miri-algorithms](https://github.com/miri-lang/miri-algorithms)** | Classic algorithms and data structures written in Miri, each with tests. |
| **[lumbolt](https://github.com/miri-lang/lumbolt)** | A browser arcade game written in Miri and computed on the GPU. |
| **[vsc-extension](https://github.com/miri-lang/vsc-extension)** | Visual Studio Code extension — syntax highlighting and editor support. |

## Start here

- **[Getting started](https://miri-lang.org/docs/getting-started/)** — install the compiler, write `hello.mi`, tour the language.
- **[GPU programming guide](https://miri-lang.org/docs/gpu/)** — residency, `forall`, on-device reduction, shared memory, atomics, interactive `gpu frame` loops.
- **[Miri for agents](https://miri-lang.org/docs/agents/)** — set up a coding agent: structured diagnostics, `miri fix`, skill packs.
- **[GPU playground](https://miri-lang.org/gpu-demos/)** — every demo with its full source.

Miri is a standalone language and compiler with its own syntax, type system and toolchain. It is pre-1.0, in beta and not production ready — the current release is v0.7.0-beta.5, there are no prebuilt binaries yet, so you build it from source, and each [release](https://github.com/miri-lang/miri/releases) records what changed. Apache-2.0.
