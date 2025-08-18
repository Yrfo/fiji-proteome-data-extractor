# fiji-proteome-data-extractor
Fiji macro to extract data from results of bio-techne's Proteome Profiler(TM) Array Kits.
It can analyze one memrane at the time. It allows some 'reasonable' rotation error in the picture and processes that error automatically.

Author: Andrei Liakhavets, 11.06.2020
Version: 0.6

Changes short history:
- 12.06.2020 - Code generalized and added config for ARY020
- 14.06.2020 - Converted to Tool set. Added function to auto adjust spot locations to the local maximum
- 05.08.2020 - Added ARY007. Simplified logic for scheme definition. Now it works as relative numbers with automatic calculation to old %
- 31.08.2022 - Added ARY022B (same scheme as ARY028). Small corrections in text
- 26.05.2023 - Added ARY009
- 11.08.2025 - Added ARY031. Public repo in github. Improvements of text&help

Macro file is 'Proteome Profiler Array Kit Tools.txt'.


# How to use
## Macro instalation

### 1st variant when you have admin rights for Fiji folder
Put the macro file to folder ..\Fiji.app\macros\toolsets in the Fiji app directory.
In running Fiji the macro toolset can be selected at any time via 'More Tools' (button '>>' on the main UI) -> 'Proteome Profiler Array Kit Tools'.

### 2nd variant
You can install (and select at the same time) marco tool set in running Fiji via menu Plugins->Macros->Install.. then select the macro file.
 
## Array kit picture preparation

The macro can process only one single membrane at once and there are few prerequisites:
1. picture should have only result membrane points on white background without any extra data, or black things. E.g. no membrane ID which is on top of it.
2. the picture should be rotated/fliped that 'Negative Control' coordinate (corner without balck points) must be in the right bottom corner, though exact 90grad rotation is not requried   

## Data extraction

The macro addes 3 buttons on the main UI 'S', 'P' and 'A':
1. S - Set process properties
2. P - Process auto location
3. A - Adjust to MaxCenter

Use 'S' to set which array kit do you want to analyze and the radius of ROI circles for data analyze.
Use 'P' to auto alocate ROI circles based on the array kit documentation where the spot should be aproximatly located. It automatically considers also some angle errors.
Use 'A' to adjust position of ROI circles to their local MaxCenters 
