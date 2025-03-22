# languages (src/data)

Path: `src/data/languages.rs`

## Module Documentation

Language definitions and data loading functionality.

This module handles loading language definitions from the languages.yml file
and preparing the necessary indices for fast language lookups.

## Table of Contents

* [fn load_language_data](#fn-load_language_data)

## Public Items

### fn load_language_data

#### Definition

```rust
pub fn load_language_data() -> (
    Vec<Language>,
    HashMap<String, usize>,
    HashMap<String, usize>,
    HashMap<String, usize>,
    HashMap<usize, usize>,
    HashMap<String, Vec<usize>>,
    HashMap<String, Vec<usize>>,
    HashMap<String, Vec<usize>>,
) {
    // ... function body
}
```

#### Documentation

Load language data from the embedded YAML files  This function returns the language definitions and various indices for fast lookups. 

##### Returns

* `(Vec<Language>, HashMap<String, usize>, HashMap<String, usize>, HashMap<String, usize>, HashMap<usize, usize>, HashMap<String, Vec<usize>>, HashMap<String, Vec<usize>>, HashMap<String, Vec<usize>>)` -
 A tuple containing: - Vec<Language>: The language definitions - HashMap<String, usize>: Name index mapping lowercase language name to index - HashMap<String, usize>: Alias index mapping lowercase alias to index - HashMap<String, usize>: Language index mapping lowercase name or alias to index - HashMap<usize, usize>: Language ID index mapping language_id to index - HashMap<String, Vec<usize>>: Extension index mapping extensions to indices - HashMap<String, Vec<usize>>: Interpreter index mapping interpreters to indices - HashMap<String, Vec<usize>>: Filename index mapping filenames to indices

