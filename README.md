# fiji-proteome-data-extractor
Fiji macro to extract data from bio-techne's proteome profiler.

/**
 * Script to analyze Proteome Profiler(TM) Array Kits 
 * It can analyze one membrane in orientation when the 'Negative Control' position is at the right bottom corner. 
 * The picture still can be rotated in some angle.
 * Currently provided predefined configs for array kits ARY028, ARY020 and ARY007. Others can be configured by these examples
 * 
 * Author: Andrei Liakhavets, 11.06.2020
 * 
 * Version: v0.5 (demo)
 * 
 * Changes:
 * 12.06.2020 - Code generalized and added config for ARY020
 * 14.06.2020 - Converted to Tool set. Added function to auto adjust spot locations to the local maximum
 * 05.08.2020 - Added ARY007. Simplified logic for scheme definition. Now it works as relative numbers with automatic calculation to old %
 * 31.08.2022 - Added ARY022B (same scheme as ARY028). Small corrections in text
 * 26.05.2023 - Added ARY009
 * 
 * How to use:
 * 1. If you have admin rights on your PC to modify folder with Fiji:
 * 		 put this file to folder ..\Fiji.app\macros\toolsets in the Fiji app directory
 * 	  Otherwise you can select in menu Plugins->Macros->Install.. then select this file
 * 2. in the running app select this toolset via 'More Tools' (button '>>' on the main UI) -> 'Array Kit Tools'
 * 3. open picture of one peace. 'Negative Control' coordinate must be in the right bottom corner. (use mirroring/rotating in some picture tools to fit the requirement) 
 * 4. three buttons 'S', 'P' and 'A' should be added to the main UI 
 * 		a. S - Set process properties
 * 		b. P - Process auto location
 * 		c. A - Adjust to MaxCenter
 */