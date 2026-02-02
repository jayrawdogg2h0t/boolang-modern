# BooLang Modern - AI Coding Agent Instructions

## Project Overview
BooLang Modern is a multi-platform programming language implementation with a Rust core compiler that targets .NET/CLR, JVM/Android, Native/LLVM, and WebAssembly. It features dynamic runtime integrations (Lua, Python, JavaScript, Kotlin) and an LSP server for IDE support.

## Architecture
- **Core Pipeline**: Source (.boo) → Lexer (indentation-aware) → ANTLR4 Parser → AST Builder → Type Checker (Hindley-Milner) → Codegen Backends
- **Backends**: .NET (netcorehost), JVM (JNI/j4rs), LLVM (inkwell), WASM (planned)
- **Dynamic Runtimes**: Lua (macros), Python (tooling), JS (web), Kotlin (JVM codegen)
- **FFI Layer**: C-compatible exports for cross-language interop

## Key Files & Directories
- `src/main.rs`: CLI entry point (compile/run commands)
- `src/ast.rs`: AST node definitions and visitors
- `src/typechecker/`: Type inference and constraint solving
- `src/codegen.rs`: Backend trait and code generation (currently stubbed)
- `grammar/BooModern.g4`: ANTLR4 grammar (indentation-based syntax)
- `kotlin/compiler/`: JVM bytecode generation via ASM
- `dotnet/BoolangInterop.Core/`: .NET FFI bindings
- `crates/c2-server/`: Command & Control server (educational purposes only)

## Build & Development Workflow
```bash
# Build Rust core with default features (dotnet, jvm, lua, python, js)
cargo build

# Build with all backends including LLVM
cargo build --all-features

# Build Kotlin/JVM components
gradle :kotlin:compiler:build

# Generate ANTLR parser (requires antlr-4.13.1-complete.jar in tools/)
java -jar tools/antlr-4.13.1-complete.jar -Dlanguage=Rust -visitor grammar/BooModern.g4 -o src/parser/generated

# Compile example
cargo run -- compile examples/showcase.boo --target dotnet
```

## Language Syntax Patterns
- **Indentation-based blocks**: Uses INDENT/DEDENT tokens (like Python)
- **Class syntax**: `class Name: INDENT members DEDENT`
- **Methods**: `def methodName(params) as ReturnType: INDENT body DEDENT`
- **Properties**: `Name as Type: INDENT get: body set: body DEDENT`
- **Generics**: `class Container[T]: ...`
- **String interpolation**: `"Hello ${name}!"`

## Code Patterns
- **FFI Exports**: Use `#[no_mangle]` and `extern "C"` for C-compatible functions
- **Error Handling**: Use `anyhow::Result` and `thiserror` for custom errors
- **AST Visitors**: Implement visitor traits for tree traversal
- **Backend Trait**: All codegen backends implement `Backend` trait with `generate()` method
- **Type Inference**: Hindley-Milner with constraint generation/solving

## Dependencies & Features
- **Cargo features**: `dotnet`, `jvm`, `lua`, `python`, `javascript`, `llvm`
- **Kotlin build**: Copies Rust shared library to `build/libs/` after compilation
- **C2 Server**: Separate crate for educational C2 infrastructure (handle with care)

## Testing
- Unit tests in `tests/`
- Integration tests in `tests/integration_test.rs`
- Benchmarks with Criterion

## Common Gotchas
- ANTLR parser generation must be run before building if grammar changes
- FFI bindings require careful memory management (Rust owns memory)
- Python integration limited to 3.10-3.12 (3.13+ has issues)
- C2 server components are for educational purposes only
