# language (src)

Path: `src/language.rs`

## Module Documentation

Language definitions and utilities.

This module defines the Language struct and related functions for
looking up languages by name, extension, or filename.

## Table of Contents

* [enum LanguageType](#enum-LanguageType)
* [struct Language](#struct-Language)
* [fn all](#fn-all)
* [fn find_by_name](#fn-find_by_name)
* [fn find_by_alias](#fn-find_by_alias)
* [fn find_by_filename](#fn-find_by_filename)
* [fn find_by_extension](#fn-find_by_extension)
* [fn find_by_interpreter](#fn-find_by_interpreter)
* [fn find_by_id](#fn-find_by_id)
* [fn lookup](#fn-lookup)
* [fn popular](#fn-popular)
* [fn unpopular](#fn-unpopular)
* [fn colors](#fn-colors)
* [fn default_alias](#fn-default_alias)
* [fn group](#fn-group)
* [fn is_popular](#fn-is_popular)
* [fn is_unpopular](#fn-is_unpopular)

## Public Items

### enum LanguageType

#### Definition

```rust
pub enum LanguageType {
    /// Data languages (JSON, YAML, etc.)
    Data,
    /// Programming languages (Rust, Python, etc.)
    Programming,
    /// Markup languages (HTML, Markdown, etc.)
    Markup,
    /// Prose languages (Text, AsciiDoc, etc.)
    Prose,
    /// Other/unclassified languages
    Other,
}
```

#### Documentation

Language type enumerations

### struct Language

#### Definition

```rust
pub struct Language {
    /// The human-readable name of the language
    pub name: String,
    
    /// The name used in filesystem paths
    pub fs_name: Option<String>,
    
    /// The type of language
    #[serde(default)]
    pub language_type: LanguageType,
    
    /// The color associated with the language (hex code)
    pub color: Option<String>,
    
    /// Alternate names or aliases for the language
    #[serde(default)]
    pub aliases: Vec<String>,
    
    /// TextMate scope for syntax highlighting
    pub tm_scope: Option<String>,
    
    /// Ace editor mode
    pub ace_mode: Option<String>,
    
    /// CodeMirror mode
    pub codemirror_mode: Option<String>,
    
    /// CodeMirror MIME type
    pub codemirror_mime_type: Option<String>,
    
    /// Whether to wrap text when displaying
    #[serde(default)]
    pub wrap: bool,
    
    /// File extensions associated with the language
    #[serde(default)]
    pub extensions: Vec<String>,
    
    /// Filenames associated with the language
    #[serde(default)]
    pub filenames: Vec<String>,
    
    /// Interpreters associated with the language
    #[serde(default)]
    pub interpreters: Vec<String>,
    
    /// Unique identifier for the language
    pub language_id: usize,
    
    /// Whether the language is popular
    #[serde(default)]
    // ... additional implementation
}
```

#### Documentation

Represents a programming or markup language.

### fn all

#### Definition

```rust
    pub fn all() -> &'static [Language] {
        Self::init();
```

#### Documentation

Get a reference to all known languages.

### fn find_by_name

#### Definition

```rust
    pub fn find_by_name(name: &str) -> Option<&'static Language> {
        Self::init();
```

#### Documentation

Look up a language by name. 

##### Arguments

* `name` - The name of the language to look up
 

##### Returns

* `Option<&Language>` - The language if found, None otherwise
### fn find_by_alias

#### Definition

```rust
    pub fn find_by_alias(alias: &str) -> Option<&'static Language> {
        Self::init();
```

#### Documentation

Look up a language by alias. 

##### Arguments

* `alias` - The alias of the language to look up
 

##### Returns

* `Option<&Language>` - The language if found, None otherwise
### fn find_by_filename

#### Definition

```rust
    pub fn find_by_filename(filename: &str) -> Vec<&'static Language> {
        Self::init();
```

#### Documentation

Look up languages by filename. 

##### Arguments

* `filename` - The filename to look up
 

##### Returns

* `Vec<&Language>` - The languages matching the filename
### fn find_by_extension

#### Definition

```rust
    pub fn find_by_extension(filename: &str) -> Vec<&'static Language> {
        Self::init();
```

#### Documentation

Look up languages by file extension. 

##### Arguments

* `filename` - The filename to extract extension from
 

##### Returns

* `Vec<&Language>` - The languages matching the extension
### fn find_by_interpreter

#### Definition

```rust
    pub fn find_by_interpreter(interpreter: &str) -> Vec<&'static Language> {
        Self::init();
```

#### Documentation

Look up languages by interpreter. 

##### Arguments

* `interpreter` - The interpreter name
 

##### Returns

* `Vec<&Language>` - The languages matching the interpreter
### fn find_by_id

#### Definition

```rust
    pub fn find_by_id(id: usize) -> Option<&'static Language> {
        Self::init();
```

#### Documentation

Get a language by its ID. 

##### Arguments

* `id` - The language ID
 

##### Returns

* `Option<&Language>` - The language if found, None otherwise
### fn lookup

#### Definition

```rust
    pub fn lookup(name: &str) -> Option<&'static Language> {
        if name.is_empty() {
    // ... function body
}
```

#### Documentation

Language lookup by name or alias. 

##### Arguments

* `name` - The name or alias to look up
 

##### Returns

* `Option<&Language>` - The language if found, None otherwise
### fn popular

#### Definition

```rust
    pub fn popular() -> Vec<&'static Language> {
        Self::init();
```

#### Documentation

Get a list of popular languages. 

##### Returns

* `Vec<&Language>` - The popular languages
### fn unpopular

#### Definition

```rust
    pub fn unpopular() -> Vec<&'static Language> {
        Self::init();
```

#### Documentation

Get a list of non-popular languages. 

##### Returns

* `Vec<&Language>` - The unpopular languages
### fn colors

#### Definition

```rust
    pub fn colors() -> Vec<&'static Language> {
        Self::init();
```

#### Documentation

Get a list of languages with assigned colors. 

##### Returns

* `Vec<&Language>` - The languages with colors
### fn default_alias

#### Definition

```rust
    pub fn default_alias(&self) -> String {
        self.name.to_lowercase().replace(" ", "-")
    }
    
    /// Get the language's group.
    ///
    /// # Returns
    ///
    /// * `Option<&Language>` - The group language if defined
    pub fn group(&self) -> Option<&'static Language> {
    // ... function body
}
```

#### Documentation

Get the default alias for a language. 

##### Returns

* `String` - The default alias
### fn group

#### Definition

```rust
    pub fn group(&self) -> Option<&'static Language> {
        Self::init();
```

#### Documentation

Get the language's group. 

##### Returns

* `Option<&Language>` - The group language if defined
### fn is_popular

#### Definition

```rust
    pub fn is_popular(&self) -> bool {
        self.popular
    }
    
    /// Check if the language is not popular.
    ///
    /// # Returns
    ///
    /// * `bool` - True if the language is not popular
    pub fn is_unpopular(&self) -> bool {
    // ... function body
}
```

#### Documentation

Check if the language is popular. 

##### Returns

* `bool` - True if the language is popular
### fn is_unpopular

#### Definition

```rust
    pub fn is_unpopular(&self) -> bool {
        !self.popular
    }
}

impl PartialEq for Language {
    // ... function body
}
```

#### Documentation

Check if the language is not popular. 

##### Returns

* `bool` - True if the language is not popular
