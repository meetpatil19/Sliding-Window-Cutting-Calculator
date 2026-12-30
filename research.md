# Research: Sliding Window Cutting & Glass Measurement Calculator

## The Problem
At my father's (Anil Patil) sliding window workshop in Shirawali, Alibag, fabricating a window starts with measuring all 4 outer sides of the wall opening (Top, Bottom, Left, Right).
From those 4 numbers, workers manually calculate the cutting sizes for the inner shutter pipes (top, bottom with bearing wheel, handle, interlock) and glass panels for 1-track, 2-track, 3-track, and 4-track windows.
Because real walls are rarely perfectly square, they have to use the smaller usable dimension and apply fixed aluminium-section deductions for `18x40` and `18x50` sections every single time.
Doing this math by hand on paper for each order takes extra time and risks costly cutting errors—especially with the `+ 5/8"` glass width rule and the `- 1.5"` bottom bearing wheel height deduction.
A small tool that takes the 4 outer measurements + track type and instantly outputs all internal shutter and glass cutting dimensions will save calculation time and reduce material waste.

## 2 Existing Solutions & Why They Do Not Fit
1. **Paid Fenestration ERP / CAD Software (e.g., WindowMaker, LogiKal, WinCalc):** Built for large uPVC/aluminium factories with licensing fees, steep learning curves, and desktop setups. Overkill for a small local workshop that just needs fast cutting sizes from 4 wall measurements.
2. **Generic Mobile Tape-Measure / Calculator Apps:** Standard calculators do not remember workshop-specific section deductions (track width deductions, `-1.5"` wheel/frame clearance, `+5/8"` glass width rule), and generic measurement apps focus on AR room scanning rather than exact inch cutting lists for 1-to-4 track sliding windows.

## 2 Sources Read
1. **Aluminium Window Fabrication Section Deduction Guides (Industry Standard Cutting Formulas)**
   - Confirms that sliding window cutting formulas depend directly on the profile series (e.g., `18x40`, `18x50`) and track count.
   - Notes that out-of-square walls require using the smaller dimension so the shutter does not jam.
   - Shows that glass size is always derived from the shutter frame with fixed glazing/channel allowances.
2. **Workshop Process Discussions (Local Aluminium Window Makers – 1/2/3/4 Track Formulas)**
   - Explains why local fabricators keep a handwritten deduction chart or notebook formula because different suppliers' profiles vary slightly.
   - Highlights the importance of bottom bearing wheel (roller) clearance in shutter height calculations.
   - Reinforces that making deductions editable (configurable constants) is critical so the workshop can tweak values for different sections or wheels.