# generated (src)

Path: `src/generated.rs`

## Module Documentation

Detection of generated source code files.

This module provides functionality to identify files that are generated
by tools rather than written by humans.

## Table of Contents

* [struct Generated](#struct-Generated)
* [fn is_generated](#fn-is_generated)

## Public Items

### struct Generated

#### Definition

```rust
pub struct Generated;
```

#### Documentation

Functionality for detecting generated files

### fn is_generated

#### Definition

```rust
    pub fn is_generated(name: &str, data: &[u8]) -> bool {
        // Check filename patterns for known generated files
        if Self::xcode_file(name) || 
        Self::intellij_file(name) || 
        Self::cocoapods(name) || 
        Self::carthage_build(name) || 
        Self::node_modules(name) ||
        Self::composer_lock(name) ||
        Self::cargo_lock(name) ||
        Self::generated_graphql_relay(name) {
    // ... function body
}
```

#### Documentation

Check if a file is generated based on its name and contents 

##### Arguments

* `name` - The name/path of the file
* `data` - The content of the file
 

##### Returns

* `bool` - True if the file is detected as generated
