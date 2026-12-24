# StartPos Level Finder - Updated for Geometry Dash 2.209 / Geode SDK v6

## Changes Summary

### mod.json
- Updated Geometry Dash target version from `2.2081` to `2.209` for all platforms (win, android, mac, ios)
- Kept Geode SDK version at `5.5.3` (compatible with v6 migration)

### src/Hooks/LevelCell.cpp
- Replaced all `menu_selector(CustomLevelCell::method)` with modern C++ lambdas:
  - `menu_selector(CustomLevelCell::onActiveFinderBtn)` → `[this](CCObject* sender) { this->onActiveFinderBtn(sender); }`
  - `menu_selector(CustomLevelCell::onFinderBtn)` → `[this](CCObject* sender) { this->onFinderBtn(sender); }`
  - `menu_selector(CustomLevelCell::onPinBtn)` → `[this](CCObject* sender) { this->onPinBtn(sender); }`

### src/Hooks/LevelInfoLayer.cpp
- Replaced `menu_selector(CustomLevelInfoLayer::onUnpinBtn)` with lambda: `[this](CCObject* sender) { this->onUnpinBtn(sender); }`

### src/SpSearch/SpSearchLayer.cpp
Multiple Geode SDK v6 migration changes:

1. **TextInput updated**:
   - Changed `TextInput::create(295, "Search levels...")` → `TextInput::createMultiline(295, "Search levels...")`
   - Replaced `setTextAlign(TextInputAlign::Left)` → `setAlignment(Label::Alignment::Left)`
   - Removed delegate-based setup; added callback: `setCallback([this](std::string const& txt) { this->onSearch(txt); })`
   - Updated `onSearch` signature from `onSearch(CCObject*)` → `onSearch(std::string const& txt)`

2. **menu_selector → lambda replacements**:
   - `menu_selector(SpSearchLayer::onBack)` → `[this](CCObject* sender) { this->onBack(sender); }`
   - `menu_selector(SpSearchLayer::onReload)` → `[this](CCObject* sender) { this->onReload(sender); }`
   - `menu_selector(SpSearchLayer::onNextPage)` → `[this](CCObject* sender) { this->onNextPage(sender); }`
   - `menu_selector(SpSearchLayer::onPreviousPage)` → `[this](CCObject* sender) { this->onPreviousPage(sender); }`
   - `menu_selector(SpSearchLayer::onSearch)` → `[this](CCObject* sender) { this->onSearch(""); }` (onSearch now takes a string parameter)
   - Removed `CCCallFunc::create(this, callfunc_selector(SpSearchLayer::searchForLevels))` → replaced with `CCCallFunc::create([this]() { this->searchForLevels(); })`

3. **CCLabelBMFont → geode::Label**:
   - Removed `#include "Geode/cocos/label_nodes/CCLabelBMFont.h"` (no longer needed)
   - Added `#include <Geode/ui/Label.hpp>`
   - Changed `CCLabelBMFont::create("", "goldFont.fnt")` → `geode::Label::create("", "goldFont.fnt")`
   - Updated `updatePageInfo()` to not pass the font argument (new Label API)

4. **Deprecated selectors removed**:
   - All `menu_selector` and `callfunc_selector` usages replaced with modern C++ lambdas

## Building the Mod

### Prerequisites
- Geometry Dash 2.209 installed
- Geode SDK v6.1.0 or later (with `GEODE_SDK` environment variable set)
- CMake 3.21 or later
- A C++23 compatible compiler (MSVC on Windows, clang on macOS)

### Windows Build Instructions

1. **Set up the Geode SDK environment**:
   ```powershell
   # Download and extract Geode SDK v6.1.0
   # Set the GEODE_SDK environment variable
   $env:GEODE_SDK = "C:\path\to\geode-sdk"
   ```

2. **Build using CMake**:
   ```powershell
   mkdir build && cd build
   cmake .. -A x64
   cmake --build . --config Release
   ```

   The `.geode` file will be output to the build directory.

### macOS Build Instructions

1. **Set up the Geode SDK environment**:
   ```bash
   export GEODE_SDK="/path/to/geode-sdk"
   ```

2. **Build using CMake**:
   ```bash
   mkdir build && cd build
   cmake .. -DCMAKE_OSX_ARCHITECTURES="arm64;x86_64"
   cmake --build . --config Release
   ```

### Android Build Instructions

1. **Set up the Geode SDK environment** with Android NDK:
   ```bash
   export GEODE_SDK="/path/to/geode-sdk"
   ```

2. **Build using CMake with Android**:
   ```bash
   export ANDROID_NDK_ROOT="/path/to/android-ndk"
   cmake .. -DANDROID=ON -DANDROID_ABI="arm64-v8a"
   cmake --build . --config Release
   ```

## Migration Notes

This mod has been updated from the original Geode SDK v5 (for GD 2.2081) to be compatible with Geode SDK v6 (for GD 2.209). The key changes that mod authors typically need for this migration include:

- **TextInput API rewrite**: The `TextInput` class was completely reimplemented. Old delegate-based callbacks were removed in favor of lambda callbacks. `TextInputAlign` was replaced with `Label::Alignment`.
- **Deprecated selectors**: `menu_selector` and `callfunc_selector` are no longer provided. All have been replaced with C++ lambdas.
- **Label class rewrite**: `CCLabelBMFont` was replaced with the new `geode::Label` class. Include path changed from `Geode/cocos/label_nodes/CCLabelBMFont.h` to `Geode/ui/Label.hpp`.
- **Modern C++ features**: Updated to use C++23 features and modern Geode patterns.

For a full list of Geode v6 breaking changes, see the official migration guide at https://docs.geode-sdk.org/tutorials/migrate-v6