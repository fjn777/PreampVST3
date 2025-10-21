# Preamp VST3 Plugin

A professional-grade preamp plugin built with JUCE framework in VST3 format.

## Features

- **Input/Output Gain Control**: ±12 dB range for precise level management
- **3-Band EQ**:
  - Low shelf at 200 Hz
  - Mid peak at 1000 Hz  
  - High shelf at 4000 Hz
  - Each band: ±12 dB adjustment
- **Drive/Saturation**: Selectable Soft, Tape, and Diode curves with level-compensated saturation
- **Output Limiter**: Built-in safety limiter with a -0.3 dB ceiling and 50 ms release
- **Input/Output Meters**: Visual peak and RMS meters with colour-coded clipping indication and peak hold
- **Modern GUI**: Clean, professional interface that displays version, build number, timestamp, and provides tooltips for every control
- **Responsive Layout**: Resizable editor that scales layout elements for different window sizes
- **Preset Metadata**: Saved presets embed plugin version, build number, and timestamp for easier migration tracking
- **Efficient Tone Updates**: Tone stack coefficients refresh only when EQ parameters change, reducing CPU overhead

## Prerequisites

Before building, ensure you have:

1. **Visual Studio 2022** (with C++ desktop development workload)
2. **JUCE Framework** (extracted to a known location)
3. **CMake** (version 3.15 or higher)

## Setup Instructions

### 1. Configure JUCE Path

Set the JUCE directory when generating the project. You can pass it via CMake:

```powershell
cmake .. -G "Visual Studio 17 2022" -A x64 -DJUCE_DIR="C:/Development/JUCE"
```

Alternatively, set an environment variable before running CMake:

```powershell
$env:JUCE_DIR = "C:/Development/JUCE"
cmake .. -G "Visual Studio 17 2022" -A x64
```

### 2. Generate Visual Studio Project

Open PowerShell in the project directory and run:

```powershell
# Create build directory
mkdir build
cd build

# Generate Visual Studio solution (replace JUCE_DIR if not set)
cmake .. -G "Visual Studio 17 2022" -A x64 -DJUCE_DIR="C:/Development/JUCE"
```

This creates `PreampVST3.sln` in the `build` folder.

### 3. Build the Plugin

**Option A: Command Line**
```powershell
cmake --build . --config Release
```

**Option B: Visual Studio**
1. Open `build/PreampVST3.sln`
2. Set configuration to **Release**
3. Build Solution (Ctrl+Shift+B)

> **Note:** Before packaging a release build, update the project version (`project(PreampVST3 VERSION ...)`) and `PLUGIN_BUILD_NUMBER` in `CMakeLists.txt`. The `PLUGIN_BUILD_TIMESTAMP` value is generated automatically during CMake configuration, and EQ parameters use listeners to avoid unnecessary recomputation between builds.

### 3b. Automated Build (GitHub Actions)

A Windows Release build runs automatically via GitHub Actions when pushing to `main` or opening a pull request. Configure repository secret `JUCE_DIR` with the absolute JUCE path on the runner. The workflow:

- Configures CMake with `JUCE_DIR` and publishes artefacts to `artifacts/`
- Builds the Release target (`cmake --build build --config Release`)
- Uploads `PreampVST3.vst3` and the current `CHANGELOG.md` as downloadable artefacts

### 4. Install the Plugin

If you want the build to copy the VST3 to a custom location, set `-DVST3_COPY_DIR="C:/Path/To/Your/VST3"` during CMake configuration. Omitting this variable disables automatic copying.

After building, the VST3 file will be located in:
```
build/PreampVST3_artefacts/Release/VST3/PreampVST3.vst3
```

Copy it manually or set `VST3_COPY_DIR` to perform the copy automatically.

## Testing the Plugin

1. Open your DAW (Reaper, FL Studio, Ableton Live, etc.)
2. Rescan VST3 plugins
3. Load "Preamp VST3" on an audio track
4. Adjust parameters:
   - **Input**: Boost signal before processing
   - **Low/Mid/High**: Shape the tone
   - **Drive**: Add saturation/warmth
   - **Output**: Set final level

## Project Structure

```
PreampVST3/
├── CMakeLists.txt          # Build configuration
├── README.md               # This file
└── Source/
    ├── PluginProcessor.h   # Audio processing header
    ├── PluginProcessor.cpp # Audio processing implementation
    ├── PluginEditor.h      # GUI header
    └── PluginEditor.cpp    # GUI implementation
```

## Parameters

| Parameter | Range | Default | Description |
|-----------|-------|---------|-------------|
| Input Gain | -12 to +12 dB | 0 dB | Pre-amplification |
| Low | -12 to +12 dB | 0 dB | Bass control (200 Hz) |
| Mid | -12 to +12 dB | 0 dB | Midrange control (1000 Hz) |
| High | -12 to +12 dB | 0 dB | Treble control (4000 Hz) |
| Drive | 0 to 10 | 0 | Saturation amount |
| Output Gain | -12 to +12 dB | 0 dB | Final output level |

## Troubleshooting

### Build Errors

**"Cannot find JUCE"**
- Verify JUCE path in `CMakeLists.txt`
- Ensure JUCE is properly extracted

**"MSBuild not found"**
- Install Visual Studio with C++ workload
- Run from "Developer Command Prompt for VS 2022"

### Plugin Not Showing in DAW

- Check if VST3 was copied to the correct location
- Rescan plugins in your DAW
- Look for "YourCompany" manufacturer or "Preamp VST3" name

### No Sound Output

- Verify input gain is not set too low
- Check drive isn't causing excessive clipping
- Ensure output gain is at audible level

## Customization

### Change Plugin Name
Edit `CMakeLists.txt` line 14:
```cmake
PRODUCT_NAME "Your Plugin Name"
```

### Adjust Company Name
Edit `CMakeLists.txt` line 11:
```cmake
COMPANY_NAME "YourCompanyName"
```

### Modify Parameters
Edit `PluginProcessor.cpp` constructor to adjust ranges, defaults, or add new parameters.

## License

This is a starter template. Add your own license as needed.

## Resources

- [JUCE Documentation](https://docs.juce.com/)
- [JUCE Forum](https://forum.juce.com/)
- [VST3 SDK Documentation](https://steinbergmedia.github.io/vst3_doc/)
- [Audio DSP Theory](https://www.dspguide.com/)

## Development Notes

- Sample Rate: Supports standard rates (44.1k, 48k, 96k, 192k)
- Latency: Zero latency (real-time processing)
- Channel Support: Mono and Stereo
- Automation: All parameters are automatable

## Future Development

See [IMPROVEMENTS.md] for a comprehensive roadmap of planned features and enhancements, including:

- Audio DSP improvements (HPF, limiter, oversampling)
- GUI enhancements (meters, analyzer, presets)
- Additional functionality (stereo width, mix control)
- User experience improvements (themes, resizing, tooltips)

The roadmap is organized in implementation phases with estimated timelines.
