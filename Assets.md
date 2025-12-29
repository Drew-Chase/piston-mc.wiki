The `Assets` module provides functionality for downloading and validating Minecraft game assets (textures, sounds, etc.) from Mojang's resource CDN.

## Structures

### Assets

The main structure representing a collection of Minecraft assets.

```rust,ignore
pub struct Assets {
	pub url: String,
	pub asset_id: String,
	pub path: Option<PathBuf>,
	pub objects: HashMap<String, AssetItem>,
}
```

| Field      | Type                         | Description                                  |
|------------|------------------------------|----------------------------------------------|
| `url`      | `String`                     | URL where the asset index was fetched from   |
| `asset_id` | `String`                     | Asset index identifier (e.g., "1.12")        |
| `path`     | `Option<PathBuf>`            | Local directory path where assets are stored |
| `objects`  | `HashMap<String, AssetItem>` | Map of asset names to their metadata         |

### AssetItem

Represents a single asset file.

```rust,ignore
pub struct AssetItem {
	pub hash: String,
	pub size: u64,
}
```

| Field  | Type     | Description                 |
|--------|----------|-----------------------------|
| `hash` | `String` | SHA1 hash of the asset file |
| `size` | `u64`    | File size in bytes          |

### AssetValidationResult

Result of validating all assets in a collection.

```rust,ignore
pub struct AssetValidationResult {
	pub asset_id: String,
	pub succeeded: Vec<String>,
	pub failed: Vec<AssetValidationFailureResult>,
}
```

| Field       | Type                                | Description                                |
|-------------|-------------------------------------|--------------------------------------------|
| `asset_id`  | `String`                            | Asset index identifier                     |
| `succeeded` | `Vec<String>`                       | List of asset names that passed validation |
| `failed`    | `Vec<AssetValidationFailureResult>` | List of assets that failed validation      |

### AssetValidationFailureResult

Details about a failed asset validation.

```rust,ignore
pub struct AssetValidationFailureResult {
	pub hash: String,
	pub reason: AssetValidationFailureReason,
}
```

### AssetValidationFailureReason

Reason why an asset failed validation.

```rust,ignore
pub enum AssetValidationFailureReason {
	FileNotFound,
	HashNotMatching,
}
```

### AssetError

Error types for asset operations.

```rust,ignore
pub enum AssetError {
	AssetNotFound { name: String, path: PathBuf },
	AssetFailedToValidate { name: String, path: PathBuf },
}
```

## Methods

### Assets::from_url()

Fetches an asset index from a URL.

```rust,ignore
pub async fn from_url(url: impl AsRef<str>) -> Result<Self>
```

**Parameters:**

- `url` - URL to the asset index JSON

**Returns:** `Result<Assets>` - The parsed asset index

### Assets::from_path()

Loads an asset index from a local file.

```rust,ignore
pub async fn from_path(path: impl AsRef<Path>) -> Result<Self>
```

**Parameters:**

- `path` - Path to the local asset index JSON file

**Returns:** `Result<Assets>` - The parsed asset index

### Assets::download()

Downloads all assets to a specified directory with parallel downloads.

```rust,ignore
pub async fn download(
	&mut self,
	directory: impl AsRef<Path>,
	parallel: u16,
	sender: Option<tokio::sync::mpsc::Sender<MultiDownloadProgress>>,
) -> Result<()>
```

**Parameters:**

- `directory` - Directory where assets will be saved
- `parallel` - Number of concurrent downloads
- `sender` - Optional channel for receiving download progress updates

**Returns:** `Result<()>` - Success or error

### Assets::validate()

Validates all downloaded assets by checking their SHA1 hashes.

```rust,ignore
pub async fn validate(&self, parallel: u16) -> Result<AssetValidationResult>
```

**Parameters:**

- `parallel` - Number of concurrent validation tasks

**Returns:** `Result<AssetValidationResult>` - Validation results for all assets

### AssetItem::get_download_url()

Gets the CDN URL for downloading this asset.

```rust,ignore
pub fn get_download_url(&self) -> String
```

**Returns:** `String` - Full URL to download the asset

### AssetItem::get_download_path()

Gets the local path where this asset should be stored.

```rust,ignore
pub fn get_download_path(&self, asset_dir: impl AsRef<Path>) -> PathBuf
```

**Parameters:**

- `asset_dir` - Base directory for asset storage

**Returns:** `PathBuf` - Full path including hash-based subdirectory

### AssetItem::validate()

Validates a single asset file.

```rust,ignore
pub fn validate(&self, asset_dir: impl AsRef<Path>) -> Result<(), AssetError>
```

**Parameters:**

- `asset_dir` - Base directory where assets are stored

**Returns:** `Result<(), AssetError>` - Success or specific error

## Examples

### Download Assets With Progress

```rust,no_run
use piston_mc::download_util::MultiDownloadProgress;
use piston_mc::manifest_v2::ManifestV2;
use piston_mc::version_manifest::VersionManifest;

#[tokio::main]
async fn main() {
	// Record the start time to measure total execution duration
	let start_time = std::time::Instant::now();

	// Fetch the Minecraft version manifest from Mojang's Piston API
	let manifest = ManifestV2::fetch().await.expect("Failed to fetch assets.");

	// Attempt to retrieve the specific version manifest for Minecraft 1.12.2
	let version: anyhow::Result<Option<VersionManifest>> = manifest.version("1.12.2").await;

	// Proceed only if the version was found successfully
	if let Ok(Some(version)) = version {
		// Fetch the asset index for this Minecraft version
		let mut assets = version.assets().await.expect("Failed to fetch assets.");

		// Configure the maximum number of concurrent download tasks
		let number_of_parallel_downloads = 100;

		// Create a channel for receiving download progress updates
		// Buffer size of 16 allows some backpressure handling between producer and consumer
		let (sender, mut receiver) = tokio::sync::mpsc::channel::<MultiDownloadProgress>(16);

		// Start the asset download task, saving files to the specified directory
		let task = assets.download("target/examples/assets", number_of_parallel_downloads, Some(sender));

		// Spawn a separate async task to handle progress updates without blocking the download
		tokio::spawn(async move {
			// Continuously receive and display progress until the channel closes
			while let Some(progress) = receiver.recv().await {
				// Convert download speed from bytes/sec to megabytes/sec for readability
				let mb_per_sec = progress.bytes_per_second as f32 / 1024.0 / 1024.0;

				// Get the total number of files to download
				let file_count = progress.files_total;

				// Get the number of files that have been downloaded so far
				let files_downloaded = progress.files_downloaded;

				// Calculate download completion percentage based on file count
				let percent = (files_downloaded as f32 / file_count as f32) * 100.0;

				// Display formatted progress: percentage, file counts, and transfer speed
				println!("Download progress: {:.2}% ({}/{}) {:.2} MB/s", percent, files_downloaded, file_count, mb_per_sec);
			}
		});

		// Await the download task completion and handle any errors
		task.await.expect("Failed to download assets.");
	}

	// Calculate the total elapsed time since the operation started
	let elapsed = start_time.elapsed();

	// Display the total execution time for benchmarking purposes
	println!("Time elapsed: {:?}", elapsed);
}
```

### Download Assets Without Progress

```rust,no_run
use piston_mc::manifest_v2::ManifestV2;
use piston_mc::version_manifest::VersionManifest;

#[tokio::main]
async fn main() {
	let manifest = ManifestV2::fetch().await.expect("Failed to fetch manifest.");

	if let Ok(Some(version)) = manifest.version("1.12.2").await {
		let mut assets = version.assets().await.expect("Failed to fetch assets.");

		// Download with 50 parallel connections, no progress reporting
		assets.download("target/examples/assets", 50, None).await.expect("Failed to download assets.");
	}
}
```

### Validate Downloaded Assets

```rust,no_run
use piston_mc::manifest_v2::ManifestV2;

#[tokio::main]
async fn main() {
	let manifest = ManifestV2::fetch().await.expect("Failed to fetch manifest.");

	if let Ok(Some(version)) = manifest.version("1.12.2").await {
		let mut assets = version.assets().await.expect("Failed to fetch assets.");

		// Download assets first
		assets.download("target/examples/assets", 50, None).await.expect("Failed to download.");

		// Validate all downloaded assets with 50 parallel validation tasks
		let result = assets.validate(50).await.expect("Validation failed.");

		println!("Validated {} assets", result.succeeded.len());
		println!("Failed: {} assets", result.failed.len());

		for failure in result.failed {
			println!("  {} - {:?}", failure.hash, failure.reason);
		}
	}
}
```

## Asset Storage Structure

Assets are stored using a hash-based directory structure:

```text
assets/
├── {asset_id}.json    # Asset index file
├── 00/
│   └── 00abc123...    # Assets with hashes starting with "00"
├── 01/
│   └── 01def456...    # Assets with hashes starting with "01"
└── ...
```

The first two characters of the SHA1 hash are used as the subdirectory name, and the full hash is the filename.

## CDN Source

Assets are downloaded from Mojang's resource CDN:

```text
https://resources.download.minecraft.net/{first-2-chars-of-hash}/{full-hash}
```
