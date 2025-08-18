# fiji-proteome-data-extractor
Fiji macro to extract data from results of Bio-Techne’s Proteome Profiler™ Array Kits.
It can analyze one membrane at a time and tolerates minor rotation errors, which are corrected automatically.

Author: Andrei Liakhavets, 11.06.2020
Version: 0.6

Changes short history:
- 12.06.2020 - Code generalized, added config for ARY020
- 14.06.2020 - Converted to Toolset. Added function to auto-adjust spot locations to the local maxima
- 05.08.2020 - Added ARY007. Simplified scheme definition (now uses relative numbers, auto-converts to old %)
- 31.08.2022 - Added ARY022B (same as ARY028). Small text corrections
- 26.05.2023 - Added ARY009
- 11.08.2025 - Added ARY031. Public repo on GitHub. Improvements of text & help

Macro file is `Proteome Profiler Array Kit Tools.txt`.

# How to use
## Macro instalation

### 1st with admin rights for Fiji folder
Put the macro file to folder `..\Fiji.app\macros\toolsets` in the Fiji app directory.
In running Fiji the macro toolset can be selected at any time via **More Tools** (button `>>` on the main UI) -> 'Proteome Profiler Array Kit Tools'.

### 2nd no needed admin rights for Fiji folder
You can install (and select at the same time) marco tool set in running Fiji via menu **Plugins->Macros->Install..** then select the macro file.
 
## Array kit picture preparation

Macro processes analyze one membrane at a time and tolerates minor rotation errors, which are corrected automatically. 

There are few prerequisites:
1. image must contain only result membrane points on white background - **no any extra data, or thimarks** (e.g. no membrane ID text).
2. image should be rotated/fliped so that 'Negative Control' (corner without balck points) must be in the bottom-right corner, though exact 90° rotation is not requried

## Data extraction

The macro addes 3 buttons on the main UI 'S', 'P' and 'A':
1. S - Set process properties
2. P - Process auto-location
3. A - Adjust to Local Maxima

Use 'S' to select array kit do you want to analyze and the radius of ROI circles for data collection.
Use 'P' to auto-locate ROI circles based on the array kit layout. It automatically considers some angle errors.
Use 'A' to refine position of ROI circles by shifting them to local maxima. 
