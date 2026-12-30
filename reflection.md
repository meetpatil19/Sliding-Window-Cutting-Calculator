# Reflection

## What I got wrong at the start
At the beginning, I thought the glass width would be smaller than the shutter width—something like subtracting 3 inches the same way height is calculated. I also didn't properly account for the bottom bearing wheel clearance (`-1.5"`) at first. It wasn't until I sat with my father (Anil Patil) at his workshop and looked at his handwritten 2-track formula in the notebook that I realized they actually **add `5/8"` (`0.625"`)** to the shutter width to get the glass width. Seeing how he dealt with uneven, fractional wall measurements (`1/16"`, `3/8"`, `7/16"`) on a phone calculator also showed me how messy real workshop math is compared to neat examples.

## What I would cut
If I had to simplify this tool for actual daily use at the workshop, I would probably cut the SVG window diagram and the CSV batch upload feature. My father usually enters one window at a time when taking an order on the phone or checking a notebook page, so a clean, mobile-friendly single-window calculator with big inputs and clear decimal + fraction (`1/8"`) outputs is what actually matters.

## Where AI helped
AI saved a lot of time on the repetitive parts: setting up the HTML/CSS dark-themed UI quickly, adding the Live Deduction Settings panel so constants can be changed live, converting the fractional measurements from my photos of the Sherabond notepad into clean decimal rows for `data.csv`, and structuring `research.md` and `README.md`.

## Where AI wasted time
AI added extra default values (`48 × 36`) that I didn't want because my father only drew that example to explain the formula, which I had to get removed. It also guessed the glass width deduction (`-3"`) before seeing the notebook photo, and gave me a Python script first when I actually wanted a browser UI (`index.html`) that I could open directly and show visually.