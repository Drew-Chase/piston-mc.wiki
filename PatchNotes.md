The `patch_notes` module provides functionality for fetching patch notes from Mojang's Launcher Content API. This enables access to release notes for Java Edition, Bedrock Edition, Minecraft Dungeons, and the Minecraft Launcher.

## Submodules

| Module     | Feature Flag           | Description                            |
|------------|------------------------|----------------------------------------|
| `java`     | `java-patch-notes`     | Minecraft: Java Edition patch notes    |
| `bedrock`  | `bedrock-patch-notes`  | Minecraft: Bedrock Edition patch notes |
| `dungeons` | `dungeons-patch-notes` | Minecraft Dungeons patch notes         |
| `launcher` | `launcher-patch-notes` | Minecraft Launcher patch notes         |

Use `patch-notes` feature to enable all submodules at once.

## Shared Structures

### PatchImage

Image data associated with a patch note entry.

```rust,ignore
pub struct PatchImage {
    pub url: String,
    pub title: String,
}
```

| Field   | Type     | Description                                                    |
|---------|----------|----------------------------------------------------------------|
| `url`   | `String` | URL path to the image (relative to launchercontent.mojang.com) |
| `title` | `String` | Title/alt text of the image                                    |

---

## Java Edition (`java`)

### JavaPatchNotes

Container for Java Edition patch notes.

```rust,ignore
pub struct JavaPatchNotes {
    pub version: u8,
    pub entries: Vec<JavaPatchEntry>,
}
```

### JavaPatchEntry

A single Java Edition patch note entry.

```rust,ignore
pub struct JavaPatchEntry {
    pub id: String,
    pub title: String,
    pub version: String,
    pub patch_type: Option<String>,  // "release", "snapshot"
    pub date: Option<String>,
    pub body: String,
    pub content_path: String,
    pub image: PatchImage,
}
```

| Field          | Type             | Description                        |
|----------------|------------------|------------------------------------|
| `id`           | `String`         | Unique identifier                  |
| `title`        | `String`         | Title of the release               |
| `version`      | `String`         | Version string (e.g., "1.20.4")    |
| `patch_type`   | `Option<String>` | Type: "release" or "snapshot"      |
| `date`         | `Option<String>` | Release date (YYYY-MM-DD)          |
| `body`         | `String`         | HTML-formatted patch notes content |
| `content_path` | `String`         | Path to full content JSON          |
| `image`        | `PatchImage`     | Associated image                   |

### Methods

```rust,ignore
impl JavaPatchNotes {
    pub async fn fetch() -> Result<JavaPatchNotes>
    pub fn by_type(&self, patch_type: &str) -> Vec<&JavaPatchEntry>
    pub fn releases(&self) -> Vec<&JavaPatchEntry>
    pub fn snapshots(&self) -> Vec<&JavaPatchEntry>
}
```

---

## Bedrock Edition (`bedrock`)

### BedrockPatchNotes

Container for Bedrock Edition patch notes.

```rust,ignore
pub struct BedrockPatchNotes {
    pub version: u8,
    pub entries: Vec<BedrockPatchEntry>,
}
```

### BedrockPatchEntry

A single Bedrock Edition patch note entry.

```rust,ignore
pub struct BedrockPatchEntry {
    pub id: String,
    pub title: String,
    pub version: String,
    pub patch_note_type: Option<String>,  // "retail", "beta"
    pub date: String,
    pub body: String,
    pub content_path: String,
    pub image: PatchImage,
}
```

| Field             | Type             | Description                        |
|-------------------|------------------|------------------------------------|
| `id`              | `String`         | Unique identifier                  |
| `title`           | `String`         | Title of the release               |
| `version`         | `String`         | Version string                     |
| `patch_note_type` | `Option<String>` | Type: "retail" or "beta"           |
| `date`            | `String`         | Release date (YYYY-MM-DD)          |
| `body`            | `String`         | HTML-formatted patch notes content |
| `content_path`    | `String`         | Path to full content JSON          |
| `image`           | `PatchImage`     | Associated image                   |

### Methods

```rust,ignore
impl BedrockPatchNotes {
    pub async fn fetch() -> Result<BedrockPatchNotes>
    pub fn by_type(&self, patch_note_type: &str) -> Vec<&BedrockPatchEntry>
    pub fn retail(&self) -> Vec<&BedrockPatchEntry>
    pub fn beta(&self) -> Vec<&BedrockPatchEntry>
}
```

---

## Minecraft Dungeons (`dungeons`)

### DungeonsPatchNotes

Container for Minecraft Dungeons patch notes.

```rust,ignore
pub struct DungeonsPatchNotes {
    pub version: u8,
    pub entries: Vec<DungeonsPatchEntry>,
}
```

### DungeonsPatchEntry

A single Minecraft Dungeons patch note entry.

```rust,ignore
pub struct DungeonsPatchEntry {
    pub id: String,
    pub title: String,
    pub version: String,
    pub date: String,
    pub body: String,
    pub content_path: String,
    pub image: PatchImage,
}
```

| Field          | Type         | Description                        |
|----------------|--------------|------------------------------------|
| `id`           | `String`     | Unique identifier                  |
| `title`        | `String`     | Title of the release               |
| `version`      | `String`     | Version string                     |
| `date`         | `String`     | Release date (YYYY-MM-DD)          |
| `body`         | `String`     | HTML-formatted patch notes content |
| `content_path` | `String`     | Path to full content JSON          |
| `image`        | `PatchImage` | Associated image                   |

### Methods

```rust,ignore
impl DungeonsPatchNotes {
    pub async fn fetch() -> Result<DungeonsPatchNotes>
    pub fn latest(&self) -> Option<&DungeonsPatchEntry>
}
```

---

## Minecraft Launcher (`launcher`)

### LauncherPatchNotes

Container for Minecraft Launcher patch notes.

```rust,ignore
pub struct LauncherPatchNotes {
    pub version: u8,
    pub entries: Vec<LauncherPatchEntry>,
}
```

### LauncherPatchEntry

A single Minecraft Launcher patch note entry.

```rust,ignore
pub struct LauncherPatchEntry {
    pub id: String,
    pub date: String,
    pub body: String,
    pub versions: LauncherVersions,
    pub highlight: Option<LauncherHighlight>,
}
```

| Field       | Type                        | Description                       |
|-------------|-----------------------------|-----------------------------------|
| `id`        | `String`                    | Unique identifier                 |
| `date`      | `String`                    | Release date (YYYY-MM-DD)         |
| `body`      | `String`                    | HTML-formatted patch notes        |
| `versions`  | `LauncherVersions`          | Platform-specific versions        |
| `highlight` | `Option<LauncherHighlight>` | Optional highlighted announcement |

### LauncherVersions

Platform-specific version numbers. All fields are optional as older entries may not have all platforms.

```rust,ignore
pub struct LauncherVersions {
    pub windows: Option<String>,
    pub osx: Option<String>,
    pub linux: Option<String>,
    pub gamecore: Option<String>,
}
```

### LauncherHighlight

Highlighted announcement for a launcher release.

```rust,ignore
pub struct LauncherHighlight {
    pub until: String,
    pub title: String,
    pub description: String,
    pub image: PatchImage,
}
```

### Methods

```rust,ignore
impl LauncherPatchNotes {
    pub async fn fetch() -> Result<LauncherPatchNotes>
    pub fn latest(&self) -> Option<&LauncherPatchEntry>
    pub fn with_highlights(&self) -> Vec<&LauncherPatchEntry>
}

impl LauncherPatchEntry {
    pub fn version_for_platform(&self, platform: &str) -> Option<&str>
}
```

---

## Examples

### Fetch Java Edition Patch Notes

```rust,no_run
use piston_mc::patch_notes::java::JavaPatchNotes;

#[tokio::main]
async fn main() {
    let patch_notes = JavaPatchNotes::fetch().await.unwrap();

    println!("Total entries: {}", patch_notes.entries.len());

    // Get only releases
    for entry in patch_notes.releases().iter().take(5) {
        println!("{} - {} ({})", entry.version, entry.title, entry.date);
    }
}
```

### Fetch Bedrock Edition Patch Notes

```rust,no_run
use piston_mc::patch_notes::bedrock::BedrockPatchNotes;

#[tokio::main]
async fn main() {
    let patch_notes = BedrockPatchNotes::fetch().await.unwrap();

    // Get retail (stable) releases only
    for entry in patch_notes.retail().iter().take(5) {
        println!("{} - {}", entry.version, entry.title);
    }
}
```

### Fetch Dungeons Patch Notes

```rust,no_run
use piston_mc::patch_notes::dungeons::DungeonsPatchNotes;

#[tokio::main]
async fn main() {
    let patch_notes = DungeonsPatchNotes::fetch().await.unwrap();

    if let Some(latest) = patch_notes.latest() {
        println!("Latest Dungeons update: {} ({})", latest.title, latest.date);
    }
}
```

### Fetch Launcher Patch Notes

```rust,no_run
use piston_mc::patch_notes::launcher::LauncherPatchNotes;

#[tokio::main]
async fn main() {
    let patch_notes = LauncherPatchNotes::fetch().await.unwrap();

    if let Some(latest) = patch_notes.latest() {
        println!("Launcher versions:");
        println!("  Windows: {}", latest.versions.windows);
        println!("  macOS: {}", latest.versions.osx);
        println!("  Linux: {}", latest.versions.linux);

        // Or use the helper method
        if let Some(ver) = latest.version_for_platform("windows") {
            println!("Windows version: {}", ver);
        }
    }
}
```

---

## API Sources

| Module   | URL                                                           |
|----------|---------------------------------------------------------------|
| Java     | https://launchercontent.mojang.com/javaPatchNotes.json        |
| Bedrock  | https://launchercontent.mojang.com/bedrockPatchNotes.json     |
| Dungeons | https://launchercontent.mojang.com/dungeonsPatchNotes.json    |
| Launcher | https://launchercontent.mojang.com/launcherPatchNotes_v2.json |
