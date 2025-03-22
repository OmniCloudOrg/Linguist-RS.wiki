# repository (src)

Path: `src/repository.rs`

## Module Documentation

Repository analysis functionality.

This module provides structures for analyzing entire repositories
and gathering language statistics.

## Table of Contents

* [struct LanguageStats](#struct-LanguageStats)
* [struct Repository](#struct-Repository)
* [fn new](#fn-new)
* [fn incremental](#fn-incremental)
* [fn load_existing_stats](#fn-load_existing_stats)
* [fn languages](#fn-languages)
* [fn language](#fn-language)
* [fn size](#fn-size)
* [fn breakdown_by_file](#fn-breakdown_by_file)
* [fn stats](#fn-stats)
* [struct DirectoryAnalyzer](#struct-DirectoryAnalyzer)
* [fn new](#fn-new)
* [fn analyze](#fn-analyze)

## Public Items

### struct LanguageStats

#### Definition

```rust
pub struct LanguageStats {
    /// Breakdown of languages by byte size
    pub language_breakdown: HashMap<String, usize>,
    
    /// Total size in bytes
    pub total_size: usize,
    
    /// Primary language
    pub language: Option<String>,
    
    /// Breakdown of files by language
    pub file_breakdown: HashMap<String, Vec<String>>,
}
```

#### Documentation

Repository analysis results

### struct Repository

#### Definition

```rust
pub struct Repository {
    /// The Git repository
    repo: Arc<GitRepository>,
    
    /// The commit ID to analyze
    commit_oid: Oid,
    
    /// Maximum tree size to consider
    max_tree_size: usize,
    
    /// Previous commit ID for incremental analysis
    old_commit_oid: Option<Oid>,
    
    /// Previous analysis results
    old_stats: Option<FileStatsCache>,
    
    /// Analysis cache
    cache: Option<FileStatsCache>,
}
```

#### Documentation

Repository analysis functionality

### fn new

#### Definition

```rust
    pub fn new<P: AsRef<Path>>(repo_path: P, commit_oid_str: &str, max_tree_size: Option<usize>) -> Result<Self> {
        let repo = GitRepository::open(repo_path)?;
```

#### Documentation

Create a new Repository for analysis 

##### Arguments

* `repo` - The Git repository
* `commit_oid_str` - The commit ID to analyze
* `max_tree_size` - Maximum tree size to consider
 

##### Returns

* `Result<Repository>` - The repository analysis instance
### fn incremental

#### Definition

```rust
    pub fn incremental<P: AsRef<Path>>(
        repo_path: P, 
        commit_oid_str: &str, 
        old_commit_oid_str: &str, 
        old_stats: FileStatsCache, 
        max_tree_size: Option<usize>
    ) -> Result<Self> {
    // ... function body
}
```

#### Documentation

Create a new Repository for incremental analysis 

##### Arguments

* `repo` - The Git repository
* `commit_oid_str` - The commit ID to analyze
* `old_commit_oid_str` - The previous commit ID
* `old_stats` - The previous analysis results
* `max_tree_size` - Maximum tree size to consider
 

##### Returns

* `Result<Repository>` - The repository analysis instance
### fn load_existing_stats

#### Definition

```rust
    pub fn load_existing_stats(&mut self, old_commit_oid_str: &str, old_stats: FileStatsCache) -> Result<()> {
        let old_commit_oid = Oid::from_str(old_commit_oid_str)?;
```

#### Documentation

Load existing analysis results 

##### Arguments

* `old_commit_oid_str` - The previous commit ID
* `old_stats` - The previous analysis results
### fn languages

#### Definition

```rust
    pub fn languages(&mut self) -> Result<HashMap<String, usize>> {
        let cache = self.get_cache()?;
```

#### Documentation

Get the breakdown of languages in the repository 

##### Returns

* `HashMap<String, usize>` - Mapping of language names to byte sizes
### fn language

#### Definition

```rust
    pub fn language(&mut self) -> Result<Option<String>> {
        let languages = self.languages()?;
```

#### Documentation

Get the primary language of the repository 

##### Returns

* `Option<String>` - The primary language name, if determined
### fn size

#### Definition

```rust
    pub fn size(&mut self) -> Result<usize> {
        let languages = self.languages()?;
```

#### Documentation

Get the total size of the repository 

##### Returns

* `usize` - The total size in bytes
### fn breakdown_by_file

#### Definition

```rust
    pub fn breakdown_by_file(&mut self) -> Result<HashMap<String, Vec<String>>> {
        let cache = self.get_cache()?;
```

#### Documentation

Get a breakdown of files by language 

##### Returns

* `HashMap<String, Vec<String>>` - Mapping of language names to file lists
### fn stats

#### Definition

```rust
    pub fn stats(&mut self) -> Result<LanguageStats> {
        let language_breakdown = self.languages()?;
```

#### Documentation

Get the complete language statistics 

##### Returns

* `Result<LanguageStats>` - The language statistics
### struct DirectoryAnalyzer

#### Definition

```rust
pub struct DirectoryAnalyzer {
    /// Root directory path
    root: PathBuf,
    
    /// Analysis cache
    cache: Option<FileStatsCache>,
}
```

#### Documentation

Analyze a directory on the filesystem

### fn new

#### Definition

```rust
    pub fn new<P: AsRef<Path>>(root: P) -> Self {
        Self {
    // ... function body
}
```

#### Documentation

Create a new DirectoryAnalyzer 

##### Arguments

* `root` - Root directory to analyze
 

##### Returns

* `DirectoryAnalyzer` - The analyzer
### fn analyze

#### Definition

```rust
    pub fn analyze(&mut self) -> Result<LanguageStats> {
        let mut file_map = HashMap::new();
```

#### Documentation

Analyze the directory 

##### Returns

* `Result<LanguageStats>` - The language statistics
