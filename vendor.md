# vendor (src)

Path: `src/vendor.rs`

## Module Documentation

Vendor detection functionality.

This module provides functionality to identify vendored files,
which are typically third-party libraries or dependencies.

## Table of Contents

* [fn is_vendored](#fn-is_vendored)

## Public Items

### fn is_vendored

#### Definition

```rust
pub fn is_vendored(path: &str) -> bool {
    VENDOR_REGEX.is_match(path).unwrap_or(false)
}

#[cfg(test)]
mod tests {
    // ... function body
}
```

#### Documentation

Check if a path is a vendored file 

##### Arguments

* `path` - The path to check
 

##### Returns

* `bool` - True if the path is a vendored file
