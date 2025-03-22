# grammars (src/data)

Path: `src/data/grammars.rs`

## Module Documentation

TextMate grammar utilities.

This module handles TextMate grammar information for syntax highlighting.

## Table of Contents

* [fn path](#fn-path)

## Public Items

### fn path

#### Definition

```rust
pub fn path() -> &'static str {
    concat!(env!("CARGO_MANIFEST_DIR"), "/grammars")
}

#[cfg(test)]
mod tests {
    // ... function body
}
```

#### Documentation

Get the path to the directory containing language grammar JSON files 

##### Returns

* `&str` - The path to the grammars directory
