The `ShaValidation` module provides SHA1 hash validation for files, ensuring downloaded files are not corrupted or tampered with.

## Structures

### SHAError

Error type for SHA validation failures.

```rust,ignore
pub enum SHAError {
	FailedValidation(String),
}
```

| Variant                    | Description                                         |
|----------------------------|-----------------------------------------------------|
| `FailedValidation(String)` | File failed SHA1 validation, contains error message |

## Functions

### validate_file()

Validates a file's SHA1 hash against an expected value.

```rust,ignore
pub fn validate_file(path: impl AsRef<Path>, hash: impl AsRef<str>) -> bool
```

**Parameters:**

- `path` - Path to the file to validate
- `hash` - Expected SHA1 hash (case-insensitive)

**Returns:** `bool` - `true` if the file's hash matches, `false` otherwise

**Notes:**

- Returns `false` if the file cannot be opened or read
- Hash comparison is case-insensitive
- Uses buffered reading for efficient processing of large files

## Examples

### Basic File Validation

```rust,no_run
use piston_mc::sha_validation::validate_file;

fn main() {
    let file_path = "downloads/client.jar";
    let expected_hash = "abc123def456...";

    if validate_file(file_path, expected_hash) {
        println!("File is valid!");
    } else {
        println!("File is corrupted or modified!");
    }
}
```

### Validate Before Using

```rust,no_run
use piston_mc::sha_validation::validate_file;
use std::path::Path;

fn load_verified_file(path: &Path, expected_hash: &str) -> Result<Vec<u8>, &'static str> {
    if !validate_file(path, expected_hash) {
        return Err("File validation failed");
    }

    std::fs::read(path).map_err(|_| "Failed to read file")
}

fn main() {
    let path = Path::new("downloads/client.jar");
    let hash = "abc123...";

    match load_verified_file(path, hash) {
        Ok(data) => println!("Loaded {} bytes", data.len()),
        Err(e) => println!("Error: {}", e),
    }
}
```

### Batch Validation

```rust,no_run
use piston_mc::sha_validation::validate_file;
use std::path::Path;

fn main() {
    let files = vec![
        ("downloads/client.jar", "hash1..."),
        ("downloads/server.jar", "hash2..."),
        ("downloads/libraries.zip", "hash3..."),
    ];

    let mut valid_count = 0;
    let mut invalid_files = Vec::new();

    for (path, hash) in &files {
        if validate_file(path, hash) {
            valid_count += 1;
        } else {
            invalid_files.push(*path);
        }
    }

    println!("{}/{} files valid", valid_count, files.len());

    if !invalid_files.is_empty() {
        println!("Invalid files:");
        for file in invalid_files {
            println!("  - {}", file);
        }
    }
}
```

## Implementation Details

The validation function:

1. Opens the file using buffered I/O
2. Reads the file in 8KB chunks
3. Updates the SHA1 hasher with each chunk
4. Computes the final hash
5. Compares the computed hash with the expected hash (case-insensitive)

This approach is memory-efficient for large files since it doesn't load the entire file into memory.

## Integration With Downloads

The `download_util` module uses this validation internally:

```rust,no_run
use piston_mc::download_util::download_and_validate_file;

#[tokio::main]
async fn main() {
    // Downloads and automatically validates the file
    download_and_validate_file(
        "https://example.com/file.jar",
        "downloads/file.jar",
        "expected_sha1_hash",
        None,
    ).await.expect("Download or validation failed");
}
```

If validation fails after download, an error is returned and you should re-download the file.
