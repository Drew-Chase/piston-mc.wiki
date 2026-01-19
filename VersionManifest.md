The `VersionManifest` module provides detailed information about a specific Minecraft version, including download URLs for the client and server JARs, asset information, and launch arguments.

## Structures

### VersionManifest

The main structure representing detailed metadata for a specific Minecraft version.

```rust,ignore
pub struct VersionManifest {
	pub id: String,
	pub main_class: String,
	pub minimal_launcher_version: u8,
	pub release_time: chrono::DateTime<chrono::Utc>,
	pub time: chrono::DateTime<chrono::Utc>,
	pub release_type: ReleaseType,
	pub arguments: Arguments,
	pub asset_index: AssetIndex,
	pub assets: String,
	pub compliance_level: Option<u8>,
	pub downloads: Downloads,
	pub java_version: Option<JavaVersion>,
	pub libraries: Vec<LibraryItem>,
}
```

| Field                      | Type                  | Description                               |
|----------------------------|-----------------------|-------------------------------------------|
| `id`                       | `String`              | Version identifier (e.g., "1.21.4")       |
| `main_class`               | `String`              | Java main class to launch the game        |
| `minimal_launcher_version` | `u8`                  | Minimum launcher version required         |
| `release_time`             | `DateTime<Utc>`       | When this version was released            |
| `time`                     | `DateTime<Utc>`       | When this manifest was last updated       |
| `release_type`             | `ReleaseType`         | Type of release (Release, Snapshot, etc.) |
| `arguments`                | `Arguments`           | Game and JVM launch arguments             |
| `asset_index`              | `AssetIndex`          | Asset index metadata                      |
| `assets`                   | `String`              | Asset version identifier                  |
| `compliance_level`         | `Option<u8>`          | Compliance level indicator                |
| `downloads`                | `Downloads`           | Client and server download information    |
| `java_version`             | `Option<JavaVersion>` | Required Java version                     |
| `libraries`                | `Vec<LibraryItem>`    | Required game libraries                   |

### Arguments

Launch arguments that can be either pre-1.13 (simple string) or post-1.13 (structured).

```rust,ignore
pub enum Arguments {
	Post113(Post113),
	Pre113(String),
}
```

### Post113

Structured launch arguments for Minecraft 1.13+.

```rust,ignore
pub struct Post113 {
	pub game: Vec<GameArgument>,
	pub jvm: Vec<GameArgument>,
}
```

### GameArgument

Individual launch argument, either plain or conditional.

```rust,ignore
pub enum GameArgument {
	Plain(String),
	Conditional(ConditionalArgument),
}
```

### ConditionalArgument

An argument that only applies when certain rules are met.

```rust,ignore
pub struct ConditionalArgument {
	pub rules: Vec<Rule>,
	pub value: ArgumentValue,
}
```

### Rule

A rule for conditional arguments based on features or OS.

```rust,ignore
pub struct Rule {
	pub action: String,
	pub features: Option<HashMap<String, bool>>,
	pub os: Option<OsRule>,
}
```

### OsRule

Operating system specific rule.

```rust,ignore
pub struct OsRule {
	pub name: Option<String>,
	pub arch: Option<String>,
	pub version: Option<String>,
}
```

| Field     | Type             | Description                                    |
|-----------|------------------|------------------------------------------------|
| `name`    | `Option<String>` | OS name (e.g., "windows", "linux", "osx")      |
| `arch`    | `Option<String>` | CPU architecture (e.g., "x86", "x86_64")       |
| `version` | `Option<String>` | Regex pattern for OS version matching          |

### AssetIndex

Metadata about the asset index for this version.

```rust,ignore
pub struct AssetIndex {
	pub id: String,
	pub sha1: String,
	pub size: u64,
	pub total_size: u64,
	pub url: String,
}
```

| Field        | Type     | Description                       |
|--------------|----------|-----------------------------------|
| `id`         | `String` | Asset index identifier            |
| `sha1`       | `String` | SHA1 hash of the asset index file |
| `size`       | `u64`    | Size of the asset index file      |
| `total_size` | `u64`    | Total size of all assets          |
| `url`        | `String` | URL to download the asset index   |

### Downloads

Contains download information for client and server.

```rust,ignore
pub struct Downloads {
	pub client: Download,
	pub server: Option<Download>,
}
```

### Download

Information about a downloadable file.

```rust,ignore
pub struct Download {
	pub id: Option<String>,
	pub sha1: String,
	pub size: u64,
	pub url: String,
}
```

| Field  | Type             | Description                 |
|--------|------------------|-----------------------------|
| `id`   | `Option<String>` | Optional identifier or path |
| `sha1` | `String`         | SHA1 hash for validation    |
| `size` | `u64`            | File size in bytes          |
| `url`  | `String`         | Download URL                |

### JavaVersion

Required Java version information.

```rust,ignore
pub struct JavaVersion {
	pub component: String,
	pub major_version: u8,
}
```

| Field           | Type     | Description                                      |
|-----------------|----------|--------------------------------------------------|
| `component`     | `String` | Java component name (e.g., "java-runtime-gamma") |
| `major_version` | `u8`     | Major Java version required (e.g., 17, 21)       |

### LibraryItem

A library dependency required by the game.

```rust,ignore
pub struct LibraryItem {
	pub name: String,
	pub downloads: LibraryDownload,
	pub rules: Option<Vec<Rule>>,
	pub natives: Option<HashMap<String, String>>,
	pub extract: Option<ExtractRules>,
}
```

| Field       | Type                              | Description                                     |
|-------------|-----------------------------------|-------------------------------------------------|
| `name`      | `String`                          | Maven-style library identifier                  |
| `downloads` | `LibraryDownload`                 | Download information for the library            |
| `rules`     | `Option<Vec<Rule>>`               | Conditional rules for when to include           |
| `natives`   | `Option<HashMap<String, String>>` | Native library mappings (OS name -> classifier) |
| `extract`   | `Option<ExtractRules>`            | Extraction rules for native libraries           |

### LibraryDownload

Download information for a library, supporting both main artifacts and platform-specific natives.

```rust,ignore
pub struct LibraryDownload {
	pub artifact: Option<Download>,
	pub classifiers: Option<HashMap<String, Download>>,
}
```

| Field         | Type                               | Description                                        |
|---------------|------------------------------------|----------------------------------------------------|
| `artifact`    | `Option<Download>`                 | Main artifact download (may be absent for natives) |
| `classifiers` | `Option<HashMap<String, Download>>` | Platform-specific native classifiers               |

### ExtractRules

Rules for extracting native library archives.

```rust,ignore
pub struct ExtractRules {
	pub exclude: Vec<String>,
}
```

| Field     | Type          | Description                                   |
|-----------|---------------|-----------------------------------------------|
| `exclude` | `Vec<String>` | Paths to exclude when extracting (e.g., "META-INF/") |

## Traits

### LibraryItemDownloader

A trait implemented on `Vec<LibraryItem>` for downloading all libraries in a version manifest.

```rust,ignore
pub trait LibraryItemDownloader {
	fn download(
		&self,
		directory: impl AsRef<Path>,
		parallel: u16,
		sender: Option<Sender<MultiDownloadProgress>>,
	) -> impl Future<Output = Result<()>>;

	fn download_with_client(
		&self,
		client: &Client,
		directory: impl AsRef<Path>,
		parallel: u16,
		sender: Option<Sender<MultiDownloadProgress>>,
	) -> impl Future<Output = Result<()>>;
}
```

#### LibraryItemDownloader::download()

Downloads all libraries to a directory.

**Parameters:**

- `directory` - Destination directory for downloaded libraries
- `parallel` - Maximum number of concurrent downloads
- `sender` - Optional channel for receiving aggregate download progress

**Returns:** `Result<()>` - Success or error

#### LibraryItemDownloader::download_with_client()

Downloads all libraries using a provided HTTP client.

**Parameters:**

- `client` - Reqwest client to use for downloads
- `directory` - Destination directory for downloaded libraries
- `parallel` - Maximum number of concurrent downloads
- `sender` - Optional channel for receiving aggregate download progress

**Returns:** `Result<()>` - Success or error

## Methods

### VersionManifest::from_url()

Fetches and parses a version manifest from a URL.

```rust,ignore
pub async fn from_url(url: impl AsRef<str>) -> Result<Self>
```

**Parameters:**

- `url` - URL to fetch the version manifest from

**Returns:** `Result<VersionManifest>` - The parsed version manifest

### VersionManifest::download_client()

Downloads the Minecraft client JAR file.

```rust,ignore
pub async fn download_client(
	&self,
	path: impl AsRef<Path>,
	validate: bool,
	sender: Option<tokio::sync::mpsc::Sender<DownloadProgress>>,
) -> Result<()>
```

**Parameters:**

- `path` - Destination path for the downloaded file
- `validate` - Whether to validate the file's SHA1 hash after download
- `sender` - Optional channel for receiving download progress updates

**Returns:** `Result<()>` - Success or error

### VersionManifest::download_server()

Downloads the Minecraft server JAR file.

```rust,ignore
pub async fn download_server(
	&self,
	path: impl AsRef<Path>,
	validate: bool,
	sender: Option<tokio::sync::mpsc::Sender<DownloadProgress>>,
) -> Result<()>
```

**Parameters:**

- `path` - Destination path for the downloaded file
- `validate` - Whether to validate the file's SHA1 hash after download
- `sender` - Optional channel for receiving download progress updates

**Returns:** `Result<()>` - Success or error (returns error if server download unavailable)

### VersionManifest::assets()

Fetches the assets manifest for this version.

```rust,ignore
pub async fn assets(&self) -> Result<Assets>
```

**Returns:** `Result<Assets>` - The assets manifest for downloading game assets

## Examples

### Download Client Without Progress

```rust,no_run
use piston_mc::{manifest_v2::ManifestV2, version_manifest::VersionManifest};
use std::path::Path;

#[tokio::main]
async fn main() {
	// Fetch the Minecraft version manifest from Mojang's Piston API
	let manifest = ManifestV2::fetch().await.expect("Failed to fetch assets.");

	// Attempt to retrieve the specific version manifest for Minecraft 1.12.2
	let version: anyhow::Result<Option<VersionManifest>> = manifest.version("1.12.2").await;

	// Proceed only if the version was found successfully
	if let Ok(Some(version)) = version {
		// Define the output path for the downloaded client JAR file
		let output = Path::new("target/examples/client-1.12.2.jar");

		// If the downloader should attempt to validate the file using the file hash
		let validate = true;

		// Download the client with SHA1 validation enabled and no progress reporting
		version.download_client(output, validate, None).await.unwrap();
	}
}
```

### Download Client With Progress

```rust,no_run
use piston_mc::{download_util::DownloadProgress, manifest_v2::ManifestV2, version_manifest::VersionManifest};
use std::path::Path;

#[tokio::main]
async fn main() {
	// Fetch the Minecraft version manifest from Mojang's Piston API
	let manifest = ManifestV2::fetch().await.expect("Failed to fetch assets.");

	// Attempt to retrieve the specific version manifest for Minecraft 1.12.2
	let version: anyhow::Result<Option<VersionManifest>> = manifest.version("1.12.2").await;

	// Proceed only if the version was found successfully
	if let Ok(Some(version)) = version {
		// Define the output path for the downloaded client JAR file
		let output = Path::new("target/examples/client-1.12.2.jar");
		// If the downloader should attempt to validate the file using the file hash
		let validate = true;

		// Create a channel for receiving download progress updates
		// Buffer size of 10 allows some backpressure handling
		let (sender, mut receiver) = tokio::sync::mpsc::channel::<DownloadProgress>(10);

		// Start the client download task with SHA1 validation enabled
		let task = version.download_client(output, validate, Some(sender));

		// Spawn a separate task to handle progress updates asynchronously
		tokio::spawn(async move {
			// Continuously receive and display progress until the channel closes
			while let Some(progress) = receiver.recv().await {
				// Calculate download completion percentage
				let percent = (progress.bytes_downloaded as f32 / progress.bytes_to_download as f32) * 100.0;
				// Convert download speed from bytes/sec to megabytes/sec
				let mb_per_sec = progress.bytes_per_second as f32 / 1024.0 / 1024.0;

				println!("Download progress: {:.2}% ({}/{} bytes) {:.2} MB/s", percent, progress.bytes_downloaded, progress.bytes_to_download, mb_per_sec);
			}
		});

		// Await the download task completion
		task.await.unwrap();
	}
}
```

### Download Server Without Progress

```rust,no_run
use piston_mc::{manifest_v2::ManifestV2, version_manifest::VersionManifest};
use std::path::Path;

#[tokio::main]
async fn main() {
	// Fetch the Minecraft version manifest from Mojang's Piston API
	let manifest = ManifestV2::fetch().await.expect("Failed to fetch assets.");

	// Attempt to retrieve the specific version manifest for Minecraft 1.12.2
	let version: anyhow::Result<Option<VersionManifest>> = manifest.version("1.12.2").await;

	// Proceed only if the version was found successfully
	if let Ok(Some(version)) = version {
		// Define the output path for the downloaded server JAR file
		let output = Path::new("target/examples/server-1.12.2.jar");

		// If the downloader should attempt to validate the file using the file hash
		let validate = true;

		// Download the server with SHA1 validation enabled and no progress reporting
		version.download_server(output, validate, None).await.unwrap();
	}
}
```

### Download Server With Progress

```rust,no_run
use piston_mc::{download_util::DownloadProgress, manifest_v2::ManifestV2, version_manifest::VersionManifest};
use std::path::Path;

#[tokio::main]
async fn main() {
	// Fetch the Minecraft version manifest from Mojang's Piston API
	let manifest = ManifestV2::fetch().await.expect("Failed to fetch assets.");

	// Attempt to retrieve the specific version manifest for Minecraft 1.12.2
	let version: anyhow::Result<Option<VersionManifest>> = manifest.version("1.12.2").await;

	// Proceed only if the version was found successfully
	if let Ok(Some(version)) = version {
		// Define the output path for the downloaded server JAR file
		let output = Path::new("target/examples/server-1.12.2.jar");
		// If the downloader should attempt to validate the file using the file hash
		let validate = true;

		// Create a channel for receiving download progress updates
		// Buffer size of 10 allows some backpressure handling
		let (sender, mut receiver) = tokio::sync::mpsc::channel::<DownloadProgress>(10);

		// Start the server download task with SHA1 validation enabled
		let task = version.download_server(output, validate, Some(sender));

		// Spawn a separate task to handle progress updates asynchronously
		tokio::spawn(async move {
			// Continuously receive and display progress until the channel closes
			while let Some(progress) = receiver.recv().await {
				// Calculate download completion percentage
				let percent = (progress.bytes_downloaded as f32 / progress.bytes_to_download as f32) * 100.0;
				// Convert download speed from bytes/sec to megabytes/sec
				let mb_per_sec = progress.bytes_per_second as f32 / 1024.0 / 1024.0;

				println!("Download progress: {:.2}% ({}/{} bytes) {:.2} MB/s", percent, progress.bytes_downloaded, progress.bytes_to_download, mb_per_sec);
			}
		});

		// Await the download task completion
		task.await.unwrap();
	}
}
```

### Download Libraries

```rust,no_run
use piston_mc::{manifest_v2::ManifestV2, version_manifest::LibraryItemDownloader};
use std::path::Path;

#[tokio::main]
async fn main() {
	// Fetch the Minecraft version manifest from Mojang's Piston API
	let manifest = ManifestV2::fetch().await.expect("Failed to fetch manifest.");

	// Get a specific version
	if let Ok(Some(version)) = manifest.version("1.21.4").await {
		// Download all libraries to the specified directory
		// Uses 50 concurrent downloads for faster retrieval
		version.libraries
			.download("libraries/1.21.4", 50, None)
			.await
			.expect("Failed to download libraries");
	}
}
```

### Download Libraries With Progress

```rust,no_run
use piston_mc::{manifest_v2::ManifestV2, version_manifest::LibraryItemDownloader};
use simple_download_utility::MultiDownloadProgress;
use std::path::Path;

#[tokio::main]
async fn main() {
	// Fetch the Minecraft version manifest from Mojang's Piston API
	let manifest = ManifestV2::fetch().await.expect("Failed to fetch manifest.");

	// Get a specific version
	if let Ok(Some(version)) = manifest.version("1.21.4").await {
		// Create a channel for receiving download progress updates
		let (sender, mut receiver) = tokio::sync::mpsc::channel::<MultiDownloadProgress>(16);

		// Start the library download task
		let task = version.libraries.download("libraries/1.21.4", 50, Some(sender));

		// Spawn a separate task to handle progress updates asynchronously
		tokio::spawn(async move {
			while let Some(progress) = receiver.recv().await {
				let percent = (progress.files_downloaded as f32 / progress.files_total as f32) * 100.0;
				let mb_per_sec = progress.bytes_per_second as f32 / 1024.0 / 1024.0;
				println!(
					"{:.2}% ({}/{} files) - {:.2} MB/s",
					percent,
					progress.files_downloaded,
					progress.files_total,
					mb_per_sec
				);
			}
		});

		// Await the download task completion
		task.await.expect("Failed to download libraries");
	}
}
```
