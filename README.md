# The Agam Programming Language

The official book for learning the Agam programming language — from first principles to advanced systems programming.

## About Agam

Agam is a next-generation compiled language that unifies Python's readability, Rust's memory safety, and C++'s raw hardware control. AI, tensor, and numerical workflows are first-class language concerns — not library wrappers.

## Reading the Book

📖 **Online:** [agam-lang.github.io/agam-book](https://agam-lang.github.io/agam-book)

## Book Structure

```
src/
├── ch01-getting-started/       # Installation, Hello World, toolchain
├── ch02-basic-concepts/        # Variables, types, functions, control flow
├── ch03-ownership-safety/      # Memory model, ownership, borrowing
├── ch04-structs-traits/        # Structs, traits, impl blocks, generics
├── ch05-enums-patterns/        # Enums, pattern matching, Option, Result
├── ch06-modules-packages/      # Module system, visibility, packages
├── ch07-error-handling/        # Error types, propagation, recovery
├── ch08-collections/           # Arrays, vectors, hashmaps, iterators
├── ch09-concurrency/           # Async, structured concurrency, channels
├── ch10-effects/               # Effect system, handlers, algebraic effects
├── ch11-gpu-computing/         # @gpu kernels, device memory, CUDA interop
├── ch12-ai-ml/                 # Tensors, autodiff, training loops
├── ch13-ffi/                   # C/C++/Python/Rust interop
├── ch14-macros-metaprogramming/ # Compile-time code generation
├── ch15-unsafe-lowlevel/       # Raw pointers, inline assembly, intrinsics
├── ch16-testing-debugging/     # agamc test, debugging, profiling
├── ch17-packaging/             # agam.toml, registry, SDK distribution
├── appendix-a-keywords/        # Complete keyword reference
├── appendix-b-operators/       # Operator precedence and traits
└── appendix-c-stdlib/          # Standard library quick reference
```

## Building the Book

```bash
# Install mdBook
cargo install mdbook mdbook-mermaid

# Build
mdbook build

# Serve locally with hot-reload
mdbook serve --open
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on writing and reviewing book content.

## License

This book is dual-licensed under [MIT](LICENSE-MIT) and [Apache 2.0](LICENSE-APACHE).
The Agam language and compiler are maintained at [agam-lang/agam](https://github.com/agam-lang/agam).
