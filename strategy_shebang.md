# shebang (src/strategy)

Path: `src/strategy/shebang.rs`

## Module Documentation

Shebang-based language detection strategy.

This strategy detects languages based on the shebang line at the
beginning of a file.

## Table of Contents

* [struct Shebang](#struct-Shebang)
* [fn interpreter](#fn-interpreter)

## Public Items

### struct Shebang

#### Definition

```rust
pub struct Shebang;
```

#### Documentation

Shebang-based language detection strategy

### fn interpreter

#### Definition

```rust
    pub fn interpreter(data: &[u8]) -> Option<String> {
        // First line must start with #!
        if data.len() < 2 || data[0] != b'#' || data[1] != b'!' {
    // ... function body
}
```

#### Documentation

Extract the interpreter from a file's shebang line 

##### Arguments

* `data` - The file data
 

##### Returns

* `Option<String>` - The extracted interpreter name, if found
