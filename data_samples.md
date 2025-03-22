# samples (src/data)

Path: `src/data/samples.rs`

## Module Documentation

Sample code utilities.

This module provides functionality for accessing sample code files
used in training the classifier.

## Table of Contents

* [struct Sample](#struct-Sample)
* [fn load_samples](#fn-load_samples)
* [fn extract_sample_data](#fn-extract_sample_data)

## Public Items

### struct Sample

#### Definition

```rust
pub struct Sample {
    /// Path to the sample file
    pub path: PathBuf,
    
    /// Language of the sample
    pub language: String,
    
    /// Filename of the sample (for filename samples)
    pub filename: Option<String>,
    
    /// Interpreter of the sample (for interpreter samples)
    pub interpreter: Option<String>,
    
    /// Extension of the sample
    pub extension: Option<String>,
}
```

#### Documentation

Sample information structure

### fn load_samples

#### Definition

```rust
pub fn load_samples() -> Result<HashMap<String, Vec<Sample>>> {
    let mut samples = HashMap::new();
```

#### Documentation

Load sample data from the samples directory 

##### Returns

* `Result<HashMap<String, Vec<Sample>>>` - Mapping of language names to samples
### fn extract_sample_data

#### Definition

```rust
pub fn extract_sample_data() -> Result<HashMap<String, HashMap<String, Vec<String>>>> {
    let samples = load_samples()?;
```

#### Documentation

Extract file extensions and interpreters from samples 

##### Returns

* `HashMap<String, HashMap<String, Vec<String>>>` - Map of languages to extension and interpreter data
