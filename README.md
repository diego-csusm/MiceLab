# MiceLab

MiceLab cleans and analyzes swimming data from DeepLabCut tracking files. You load a dorsal (top) and a lateral (side) CSV file, remove tracking errors on a graph, and calculate swimming and limb measurements. You don't need to write any code.

It was built for research on how the salt marsh harvest mouse swims. It replaces a workflow that previously ran in R.

> **Status:** MiceLab has not yet been checked against the original R analysis. Don't use its measurements in publications until it has.

MiceLab comes in two versions with the same layout:

- **Desktop app** (`main.py`), built with PySide6 and Matplotlib.
- **Browser version** (`index.html`), which runs the same Python code in the browser through Pyodide. Your files stay on your computer.

## Features

- **Import:** a dorsal and a lateral CSV file, with three header rows from DeepLabCut.
- **Graphs:** plot any coordinate against time. Hover over a point to see its time, value and frame.
- **Graph tools:** inspect, pan, zoom, crop and remove points. Back, Forward and Fit change the view.
- **Cleaning:** remove spikes automatically, or set time and value limits by hand or with presets.
- **Undo and redo:** reverse up to 30 data changes. The imported data never change.
- **Raw and Processed views:** compare the imported data with your cleaned copy.
- **Preparation:** fill gaps, convert to meters and detrend, then center and smooth.
- **Kinematics:** up to 13 measurements per file.
- **Export:** save graphs as PNG, PDF or SVG (PNG only in the browser), cleaned data as CSV, and measurements as CSV.

## Run the desktop app

You need Python 3. It has been tested with Python 3.12.

```bash
git clone https://github.com/diego-csusm/MiceLab.git
cd MiceLab
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

## Run the browser version

The browser version needs a web server, because browsers won't load its Python files straight from disk. From the `MiceLab` folder, run:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>. The first visit downloads about 26 MB (Python, NumPy, pandas and SciPy), so it needs an internet connection. Later visits are faster.

The page can also be hosted on GitHub Pages, from the `main` branch and the root folder. `.nojekyll` is already included.

## How to use it

1. **Load your files.** Under **1. Input Data**, choose a dorsal CSV and a lateral CSV.
2. **Check the parameters.** Under **2. Calibration Parameters**, confirm the frame rate and calibrations, then press **Register Parameters**.
3. **Choose a signal.** Pick a dataset and a variable, such as Tail Tip X.
4. **Clean the data.**
   - Leave the limit fields blank and press **Apply Filter** to remove spikes. Each removed point appears as a red X.
   - To keep only part of the recording, choose a preset or enter limits, then press **Apply Filter**. You can also choose **Crop** and drag across the graph.
   - To remove one point, choose **Remove** and click it. Press **Esc** when you're done.
   - **Undo**, **Redo** and **Reset Data** reverse your changes.
5. **Prepare a signal (optional).** Open **4. Preparation** and run **Fill Gaps**, **Convert and Detrend**, then **Standardize and Smooth**, in that order. The drop-down sets which polynomial order (Poly 1, 2 or 3) the detrend uses.
6. **Calculate.** Open **5. Kinematics** and press **Calculate Kinematics**.
7. **Save your work.** Open **6. Export** to save the graph, the cleaned data or the measurements.

**Crop to the steady swimming before you calculate.** Tracking usually breaks down when the mouse leaves the camera view. That error distorts the swimming velocity, even though the number looks reasonable. On our sample recording, the whole recording gave 0.08 m/s, but the steady section (0.2 to 1.0 s) gave about 0.32 m/s.

Any edit, and any change to the parameters, clears the prepared signals and the results, so recalculate after each change.

## Input files

MiceLab reads DeepLabCut CSV files with three header rows: scorer, body part and coordinate. The first column must be the frame number.

It looks for these body parts: `SnoutTip`, `TailTip`, `TailBase`, `MTP` and `Ankle`, each with `x` and `y`. A missing body part is shown as empty rather than causing an error. The MTP and ankle are usually only in the lateral file.

## Parameters

| Parameter | Meaning | Default |
|---|---|---|
| FPS | Camera frame rate, in frames per second | 250 |
| Latcal | Lateral calibration, in meters per pixel | 0.00026895 |
| Dorscal | Dorsal calibration, in meters per pixel | 0.00027257 |
| Poly 1, 2, 3 | Polynomial orders available for detrending | 4, 3, 2 |
| Tail Diameter | Mouse tail diameter, in meters | 0.00225 |

## Measurements

From each file that has the right body parts:

- **Swimming:** swimming velocity.
- **Tail:** tail tip frequency, amplitude and lateral velocity.
- **Hind foot (lateral file only):** hindfoot length, mean hindfoot angle, mean absolute angular velocity, MTP frequency and amplitude, stroke length, power and recovery phase durations, and their ratio.

A measurement is left out if there isn't enough valid data for it.

## Exported files

- **Processed CSV:** one row per frame, with `frame` and `time_s` columns. The end of each column name gives the unit and stage: `_px` (cleaned), `_px_gaps_filled`, `_m_detrended` or `_m_smoothed`. Missing values are empty cells.
- **Kinematic results:** one row per measurement, with `dataset`, `measurement`, `value` and `unit` columns.

## Project structure

```text
main.py          Starts the desktop app
gui.py           Main window and its actions
layout.py        Desktop panels and controls
plotting.py      Desktop graph and graph toolbar
styles.qss       Desktop style sheet
data.py          Reads tracking CSV files        (shared)
processing.py    Cleaning and preparation        (shared)
kinematics.py    Measurement formulas            (shared)
index.html       Browser version page
web/app.js       Browser interface and graphs
web/app.py       Browser controller, runs in Pyodide
web/style.css    Browser style sheet
```

Both versions use `data.py`, `processing.py` and `kinematics.py`, so a fix to the analysis reaches both. Interface changes do not, so repeat them in `web/app.py` and `web/app.js`.

When you change the site, raise both `?v=` numbers in `index.html` so returning visitors get the new files.

## Credits

Built by CSUSM Capstone Team 6 (Fall 2026): Alfredo Brian Gonzalez, Joshua Vu, Miguel Diosdado, Nathan Truong Nguyen and Robert A Dollete. Industry mentor: Professor Diego Sustaita. Sponsor: CSUSM CSTEM.
