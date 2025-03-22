# mod (src/strategy)

Path: `src/strategy/mod.rs`

## Module Documentation

Language detection strategies.

This module contains various strategies for detecting the language
of a file based on different criteria.

## Table of Contents

* [mod extension](#mod-extension)
* [mod filename](#mod-filename)
* [mod manpage](#mod-manpage)
* [mod modeline](#mod-modeline)
* [mod shebang](#mod-shebang)
* [mod xml](#mod-xml)
* [enum StrategyType](#enum-StrategyType)
* [trait Strategy](#trait-Strategy)

## Public Items

### mod extension

#### Definition

```rust
pub mod extension;
```

### mod filename

#### Definition

```rust
pub mod filename;
```

### mod manpage

#### Definition

```rust
pub mod manpage;
```

### mod modeline

#### Definition

```rust
pub mod modeline;
```

### mod shebang

#### Definition

```rust
pub mod shebang;
```

### mod xml

#### Definition

```rust
pub mod xml;
```

### enum StrategyType

#### Definition

```rust
pub enum StrategyType {
    /// Modeline-based strategy
    Modeline(modeline::Modeline),
    /// Filename-based strategy
    Filename(filename::Filename),
    /// Shebang-based strategy
    Shebang(shebang::Shebang),
    /// Extension-based strategy
    Extension(extension::Extension),
    /// XML detection strategy
    Xml(xml::Xml),
    /// Manpage detection strategy
    Manpage(manpage::Manpage),
    /// Heuristics-based strategy
    Heuristics(crate::heuristics::Heuristics),
    /// Classifier-based strategy
    Classifier(crate::classifier::Classifier),
}
```

#### Documentation

Enum-based language detection strategy

### trait Strategy

#### Definition

```rust
pub trait Strategy: Send + Sync {
    /// Try to detect languages for a blob using this strategy.
    ///
    /// # Arguments
    ///
    /// * `blob` - The blob to analyze
    /// * `candidates` - Optional list of candidate languages from previous strategies
    ///
    /// # Returns
    ///
    /// * `Vec<Language>` - Languages that match the blob according to this strategy
    fn call<B: BlobHelper + ?Sized>(&self, blob: &B, candidates: &[Language]) -> Vec<Language>;
}
```

#### Documentation

Trait for language detection strategies

