# Changelog

## 0.9.0

_2027-01-02_

### ℹ️ Miscellaneous
- Updated dependencies
- Downgrade `kotlin-stdlib` to latest 2.0 version as target is still Kotlin 2.0
- Kotlin module name changed from `gradle-oci-junit-jupiter` to `org.sgtsilvio.gradle.oci.junit.jupiter`


## 0.8.0

_2025-10-26_

### ℹ️ Miscellaneous
- Updated dependencies


## 0.7.0

_2025-03-30_

### ℹ️ Miscellaneous
- Updated dependencies


## 0.6.0

_2024-07-28_

### ✨ Improvements
- Avoid unnecessary multiple cleanups of the same image

### ℹ️ Miscellaneous
- Updated dependencies


## 0.5.0

_2024-06-04_

### 🐞 Bug fixes
- Handle null response of `com.github.dockerjava.api.model.Image.getRepoTags()`

### ℹ️ Miscellaneous
- Updated dependencies


## 0.4.0

_2024-03-14

### ✨ Improvements
- Add debug logging

### ℹ️ Miscellaneous
- Updated dependencies_


## 0.3.0

_2024-01-20_

### 🌟 Features
- Cleanup leftover images from previous test runs
  - Images might not be deleted when cancelling builds
  - Images might not be deleted when the test process crashes

### ✨ Improvements
- Cleanup images also with a shutdown hook, in addition to the JUnit hook


## 0.2.0

_2024-01-20_

### ✨ Improvements
- Avoid docker client initialization if no images have been loaded
- `OciImages` is now thread-safe

### ℹ️ Miscellaneous
- Updated dependencies


## 0.1.0

_2023-09-10_
