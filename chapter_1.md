# Rust Notes - Chapter 1

## ["The Book"](https://doc.rust-lang.org/stable/book/index.html)

### Notes

- Function body uses {} like JavaScript
- End of expression uses `;` like JavaScript
- `//` Starts a comment, like JavaScript
- Special `main` function, first code that runs
- `println!()` calls a Rust macro
  - `!` indicates macro
  - `println()` calls a named function
  - Rust macros generate code to extend Rust syntax, special rules
- Compiling and running are separate steps
- Packages of code are called crates

### How to use `rustfmt`

Format an entire Cargo project

```bash
cd /path/to/your/project
cargo fmt            # formats all Rust files in the workspace
cargo fmt --all      # include all crates in a workspace
cargo fmt -- --check # CI-friendly: fails if anything would be reformatted
```

Format a single file

```bash
rustfmt src/main.rs
```

### Compiling and Running

```bash
rustc main.rs
```

-> main, a binary executable

To run:

```bash
./main
```

Compiling with `rustc` is fine for simple programs, really should use Cargo

### Cargo

Rust's build system and package manager. It does A LOT. Use Cargo.

- Compared to Python, it's like: `pip+venv+setuptools/wheel+pytest`
- Compared to JavaScript, it's like: `npm+node+vite+jest`

```bash
cargo new hello_cargo
cd hello_cargo

cargo init  // creates Cargo.toml automatically
cargo build // creates executable in debug directory

./target/debug/cargo_init_test  // run file in /debug

cargo run  // compile and run in one command. popular
cargo check  // checks compile-ability without creating executable
```

Initializes a new Git repository and .gitignore file. Configures `Cargo.toml` file. Cargo places hello_world code in `src` directory. Source files live in `src`. Top level for README.md, license, config, etc.

When you're ready for release, use `cargo build --release`, which compiles with optimizations. Executable goes into `target/release`. Optimizations make the Rust code run faster, but takes longer to compile. Use `cargo build` during development, `cargo build --release` for production.

[Cargo documentation](https://doc.rust-lang.org/cargo/).


