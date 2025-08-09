# green_cli Rust Port

This repository contains the Rust port of the green_cli project. The original Python implementation is included as a submodule for reference, and the Rust implementation is being developed in the `green_cli-rs` submodule.

## Repository Setup

### 1. Clone with Submodules

If you haven't cloned this repository yet:
```bash
git clone --recurse-submodules <repository-url>
cd green_cli-rs-work
```

If you've already cloned without submodules:
```bash
git submodule init
git submodule update
```

### 2. Pull All Submodules

To ensure all submodules are up to date:
```bash
git submodule update --init --recursive
```

### 3. Set Source Submodule to Specific Commit

The source submodule (`green_cli`) must be set to commit `94994e8690da2d20cfc3366c71a87ee4d357c453`:

```bash
cd green_cli
git checkout 94994e8690da2d20cfc3366c71a87ee4d357c453
cd ..
```

## Development Instructions

### Project Structure

- `green_cli/` - Original Python implementation (source submodule)
- `green_cli-rs/` - Rust port (project submodule)

### Porting Guidelines

When porting code from `green_cli` to `green_cli-rs`, ensure **comprehensive implementation** of:

1. **All Functionality**
   - Every feature from the Python implementation must be ported
   - Maintain feature parity with the original implementation
   - Preserve all command-line interfaces and options
   - Ensure all algorithms and business logic are accurately translated

2. **Comprehensive Testing**
   - Write unit tests for all functions and methods
   - Create integration tests for all CLI commands
   - Ensure test coverage matches or exceeds the original Python tests
   - Port all existing Python tests to Rust equivalents
   - Add property-based tests where applicable
   - Test error handling and edge cases thoroughly

3. **Comprehensive Documentation**
   - Document all public APIs with rustdoc comments
   - Include examples in documentation
   - Create module-level documentation explaining the purpose and usage
   - Document any deviations from the Python implementation and rationale
   - Maintain a migration guide for users moving from Python to Rust version
   - Include inline comments for complex algorithms or business logic

### Development Workflow

1. **Study the Source**
   - Review the Python code in `green_cli/` thoroughly
   - Understand the architecture and design patterns used
   - Identify all dependencies and their Rust equivalents

2. **Implement in Rust**
   - Work in the `green_cli-rs/` directory
   - Follow Rust best practices and idioms
   - Use appropriate Rust crates for functionality (e.g., `clap` for CLI parsing)
   - Maintain the same module structure where it makes sense

3. **Test Thoroughly**
   ```bash
   cd green_cli-rs
   cargo test
   cargo test --doc
   cargo tarpaulin  # for coverage reporting
   ```

4. **Document Everything**
   ```bash
   cargo doc --open
   ```

5. **Verify Feature Parity**
   - Compare outputs between Python and Rust versions
   - Ensure all commands produce identical results
   - Validate performance improvements

### Key Areas to Port

Based on the green_cli structure, ensure you port:

- [ ] Core CLI structure and argument parsing
- [ ] All subcommands and their options
- [ ] Configuration management
- [ ] Error handling and user feedback
- [ ] Any networking or API interactions
- [ ] File I/O operations
- [ ] Data serialization/deserialization
- [ ] Cryptographic operations (if any)
- [ ] Logging and debugging features

### Testing Requirements

For each module/feature ported:

1. **Unit Tests**
   - Test individual functions in isolation
   - Mock external dependencies
   - Test both success and failure cases

2. **Integration Tests**
   - Test complete command workflows
   - Verify file outputs
   - Test with various input combinations

3. **Documentation Tests**
   - Ensure all code examples in docs compile and run
   - Keep examples up to date with API changes

### Documentation Standards

Every public item should include:

```rust
/// Brief one-line description.
///
/// More detailed explanation of what this does,
/// when to use it, and any important notes.
///
/// # Arguments
///
/// * `param1` - Description of first parameter
/// * `param2` - Description of second parameter
///
/// # Returns
///
/// Description of return value
///
/// # Errors
///
/// Description of possible errors
///
/// # Examples
///
/// ```
/// use green_cli_rs::example;
/// 
/// let result = example::function(arg1, arg2)?;
/// assert_eq!(result, expected);
/// ```
pub fn function(param1: Type1, param2: Type2) -> Result<ReturnType, Error> {
    // implementation
}
```

### Commit Guidelines

- Make atomic commits for each feature/module ported
- Use clear commit messages describing what was ported
- Reference the corresponding Python module/file in commit messages
- Example: `Port wallet management from green_cli/wallet.py`

## Building and Running

```bash
cd green_cli-rs
cargo build --release
cargo run -- <arguments>
```

## Contributing

When contributing to this port:

1. Ensure all tests pass
2. Maintain or improve code coverage
3. Update documentation for any changes
4. Follow Rust style guidelines (use `cargo fmt` and `cargo clippy`)
5. Create detailed pull requests explaining what was ported

## Progress Tracking

Track porting progress in the issue tracker or a dedicated PORTING_STATUS.md file, documenting:
- Which modules have been ported
- Which are in progress
- Which are yet to be started
- Any blockers or challenges encountered

## License

[Specify the license here, ensuring it's compatible with the original green_cli license]
