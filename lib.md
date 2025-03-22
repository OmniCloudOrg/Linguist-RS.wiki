# lib (src)

Path: `src/lib.rs`

## Module Documentation

Linguist library for language detection.

This is a Rust port of GitHub's Linguist, which is used to detect programming languages
in repositories based on file extensions, filenames, and content analysis.

## Table of Contents

* [mod blob](#mod-blob)
* [mod classifier](#mod-classifier)
* [mod generated](#mod-generated)
* [mod heuristics](#mod-heuristics)
* [mod language](#mod-language)
* [mod repository](#mod-repository)
* [mod strategy](#mod-strategy)
* [mod vendor](#mod-vendor)
* [mod data](#mod-data)
* [enum Error](#enum-Error)
* [type Result](#type-Result)
* [fn detect](#fn-detect)

## Public Items

### mod blob

#### Definition

```rust
pub mod blob;
```

### mod classifier

#### Definition

```rust
pub mod classifier;
```

### mod generated

#### Definition

```rust
pub mod generated;
```

### mod heuristics

#### Definition

```rust
pub mod heuristics;
```

### mod language

#### Definition

```rust
pub mod language;
```

### mod repository

#### Definition

```rust
pub mod repository;
```

### mod strategy

#### Definition

```rust
pub mod strategy;
```

### mod vendor

#### Definition

```rust
pub mod vendor;
```

### mod data

#### Definition

```rust
pub mod data;
```

### enum Error

#### Definition

```rust
pub enum Error {
    #[error("IO error: {0}")]
    Io(#[from] std::io::Error),
    
    #[error("Git error: {0}")]
    Git(#[from] git2::Error),
    
    #[error("Yaml error: {0}")]
    Yaml(#[from] serde_yaml::Error),
    
    #[error("JSON error: {0}")]
    Json(#[from] serde_json::Error),
    
    #[error("Regex error: {0}")]
    Regex(#[from] regex::Error),
    
    #[error("Fancy regex error: {0}")]
    FancyRegex(#[from] fancy_regex::Error),
    
    #[error("Encoding error: {0}")]
    Encoding(#[from] std::string::FromUtf8Error),
    
    #[error("Unknown language: {0}")]
    UnknownLanguage(String),
    
    #[error("{0}")]
    Other(String),
}
```

#### Documentation

Error type for Linguist operations

### type Result

#### Definition

```rust
pub type Result<T> = std::result::Result<T, Error>;
```

### fn detect

#### Definition

```rust
pub fn detect<B: BlobHelper + ?Sized>(blob: &B, allow_empty: bool) -> Option<Language> {
    // Bail early if the blob is binary or empty
    if blob.likely_binary() || blob.is_binary() || (!allow_empty && blob.is_empty()) {
    // ... function body
}
```

#### Documentation

Detects the language of a blob. 

##### Arguments

* `blob` - A blob object implementing the BlobHelper trait
* `allow_empty` - Whether to allow empty files
 

##### Returns

* `Option<Language>` - The detected language or None if undetermined
