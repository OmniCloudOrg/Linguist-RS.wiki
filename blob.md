# blob (src)

Path: `src/blob.rs`

## Module Documentation

Blob functionality for analyzing file contents.

This module provides traits and implementations for accessing and
analyzing file contents, both from the filesystem and from git repositories.

## Table of Contents

* [trait BlobHelper](#trait-BlobHelper)
* [struct FileBlob](#struct-FileBlob)
* [fn new](#fn-new)
* [fn from_data](#fn-from_data)
* [struct LazyBlob](#struct-LazyBlob)
* [fn new](#fn-new)

## Public Items

### trait BlobHelper

#### Definition

```rust
pub trait BlobHelper {
    /// Get the name/path of the blob
    fn name(&self) -> &str;
    
    /// Get the file extension
    fn extension(&self) -> Option<String>;
    
    /// Get all extensions in a multi-extension filename
    fn extensions(&self) -> Vec<String>;
    
    /// Get the file data
    fn data(&self) -> &[u8];
    
    /// Get the size of the blob in bytes
    fn size(&self) -> usize;
    
    /// Check if the blob is a symlink
    fn is_symlink(&self) -> bool;
    
    /// Check if the file is binary
    fn is_binary(&self) -> bool;
    
    /// Check if the file is likely binary based on its MIME type
    fn likely_binary(&self) -> bool;
    
    /// Check if the file is empty
    fn is_empty(&self) -> bool {
        self.size() == 0 || self.data().is_empty()
    }
    
    /// Check if the file is a text file
    fn is_text(&self) -> bool {
        !self.is_binary()
    }
    
    /// Check if the file is an image
    fn is_image(&self) -> bool {
        match self.extension() {
            Some(ext) => {
                let ext = ext.to_lowercase();
                [".png", ".jpg", ".jpeg", ".gif"].contains(&ext.as_str())
            }
            None => false,
        }
    }
    
    /// Check if the file is vendored
    fn is_vendored(&self) -> bool {
        VENDORED_REGEXP.is_match(self.name()).unwrap_or(false)
    }
    
    // ... additional implementation
}
```

#### Documentation

Trait for objects that provide blob-like functionality

### struct FileBlob

#### Definition

```rust
pub struct FileBlob {
    path: PathBuf,
    name: String,
    data: Vec<u8>,
    symlink: bool,
}
```

#### Documentation

A blob implementation for files on disk

### fn new

#### Definition

```rust
    pub fn new<P: AsRef<Path>>(path: P) -> Result<Self> {
        let path = path.as_ref();
```

#### Documentation

Create a new FileBlob from a path

### fn from_data

#### Definition

```rust
    pub fn from_data<P: AsRef<Path>>(path: P, data: Vec<u8>) -> Self {
        let path = path.as_ref();
```

#### Documentation

Create a new FileBlob with in-memory data

### struct LazyBlob

#### Definition

```rust
pub struct LazyBlob {
    repo: Arc<git2::Repository>,
    oid: git2::Oid,
    path: String,
    mode: Option<String>,
    data: UnsafeCell<Option<Vec<u8>>>,
    size: UnsafeCell<Option<usize>>,
}
```

#### Documentation

A blob implementation for lazy-loaded git blobs

### fn new

#### Definition

```rust
    pub fn new(repo: Arc<git2::Repository>, oid: git2::Oid, path: String, mode: Option<String>) -> Self {
        Self {
    // ... function body
}
```

#### Documentation

Create a new LazyBlob from a git repository

