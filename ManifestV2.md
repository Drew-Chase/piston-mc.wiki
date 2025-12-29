The `ManifestV2` module provides access to Mojang's Piston Meta API, allowing you to fetch and query the Minecraft version manifest.

## Structures

### ManifestV2

The main structure representing the complete version manifest from Mojang.

```rust,ignore
pub struct ManifestV2 {
	pub latest: LatestManifest,
	pub versions: Vec<Version>,
}
```

| Field      | Type             | Description                                                  |
|------------|------------------|--------------------------------------------------------------|
| `latest`   | `LatestManifest` | Contains the latest release and snapshot version identifiers |
| `versions` | `Vec<Version>`   | Complete list of all Minecraft versions                      |

### LatestManifest

Contains identifiers for the most recent versions.

```rust,ignore
pub struct LatestManifest {
	pub release: String,
	pub snapshot: String,
}
```

| Field      | Type     | Description                                           |
|------------|----------|-------------------------------------------------------|
| `release`  | `String` | The latest stable release version ID (e.g., "1.21.4") |
| `snapshot` | `String` | The latest development snapshot version ID            |

### Version

Represents a single Minecraft version entry.

```rust,ignore
pub struct Version {
	pub id: String,
	pub release_type: ReleaseType,
	pub url: String,
	pub time: chrono::DateTime<chrono::Utc>,
	pub release_time: chrono::DateTime<chrono::Utc>,
	pub sha1: String,
	pub compliance_level: u8,
}
```

| Field              | Type            | Description                                   |
|--------------------|-----------------|-----------------------------------------------|
| `id`               | `String`        | Version identifier (e.g., "1.21.4", "24w46a") |
| `release_type`     | `ReleaseType`   | The type of release                           |
| `url`              | `String`        | URL to the version's detailed manifest JSON   |
| `time`             | `DateTime<Utc>` | When this version entry was last updated      |
| `release_time`     | `DateTime<Utc>` | When this version was originally released     |
| `sha1`             | `String`        | SHA1 hash of the version manifest             |
| `compliance_level` | `u8`            | Compliance level indicator                    |

### ReleaseType

An enum representing the type of Minecraft release.

```rust,ignore
pub enum ReleaseType {
	Release,   // Stable release
	Snapshot,  // Development snapshot
	OldBeta,   // Legacy beta versions
	OldAlpha,  // Legacy alpha versions
}
```

## Methods

### ManifestV2::fetch()

Fetches the version manifest from Mojang's Piston Meta API.

```rust,ignore
pub async fn fetch() -> Result<ManifestV2>
```

**Returns:** `Result<ManifestV2>` - The complete version manifest

### ManifestV2::version()

Retrieves the detailed `VersionManifest` for a specific version ID.

```rust,ignore
pub async fn version(&self, id: impl AsRef<str>) -> Result<Option<VersionManifest>>
```

**Parameters:**

- `id` - The version identifier to look up (e.g., "1.21.4", "1.12.2")

**Returns:** `Result<Option<VersionManifest>>` - The version manifest if found, `None` if the version doesn't exist

### ManifestV2::releases()

Returns only stable release versions, filtering out snapshots and legacy versions.

```rust,ignore
pub fn releases(&self) -> Vec<Version>
```

**Returns:** `Vec<Version>` - List of stable release versions only

### Version::manifest()

Fetches the detailed `VersionManifest` for this specific version.

```rust,ignore
pub async fn manifest(&self) -> Result<VersionManifest>
```

**Returns:** `Result<VersionManifest>` - The detailed version manifest

## Examples

### Fetching All Minecraft Versions

```rust,no_run
use piston_mc::manifest_v2::{ManifestV2, Version};

#[tokio::main]
async fn main() {
	// Fetch the Minecraft version manifest from Mojang's Piston API
	let manifest = ManifestV2::fetch().await.expect("Failed to fetch manifest.");

	// Display the most recent stable release version identifier
	println!("Latest Release: {}", manifest.latest.release);
	// Display the most recent development snapshot version identifier
	println!("Latest Snapshot: {}", manifest.latest.snapshot);

	// Filter and collect only stable release versions (excludes snapshots, beta, alpha)
	let releases: Vec<Version> = manifest.releases();
	// Iterate through and display each stable release version
	for release in releases {
		println!("Release: {}", release.id);
	}

	// Iterate through every version in the manifest
	// This includes all release types: stable releases, snapshots, old_beta, and old_alpha
	for version in manifest.versions {
		// Display the version type (e.g., "Release", "Snapshot") alongside its identifier
		println!("{}: {}", version.release_type, version.id);
	}
}
```

### Fetching a Specific Version

```rust,no_run
use piston_mc::{manifest_v2::ManifestV2, version_manifest::VersionManifest};

#[tokio::main]
async fn main() {
	// Fetch the Minecraft version manifest from Mojang's Piston API
	let manifest = ManifestV2::fetch().await.expect("Failed to fetch manifest.");

	// Attempt to retrieve the specific version manifest for Minecraft 1.12.2
	let version: anyhow::Result<Option<VersionManifest>> = manifest.version("1.12.2").await;

	// Proceed only if the version was found successfully
	if let Ok(Some(version)) = version {
		// Display basic version information
		println!("Version: {}", version.id);
		println!("Release Type: {}", version.release_type);
		println!("Release Time: {}", version.release_time);
	}
}
```

## API Source

The manifest is fetched from Mojang's official Piston Meta API:

```text
https://piston-meta.mojang.com/mc/game/version_manifest_v2.json
```
