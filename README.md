# Virtual Drive

Finds street signs in video from city trucks, groups repeat sightings of the same sign, and helps a person check them in a review spreadsheet. The checked rows become a CSV with a latitude and longitude for each sign, for the GIS team.

This is an in-progress internship project. The sign detector is an early version, and its accuracy is still being measured (see Status below). **The model proposes and a person confirms: nothing is meant to go into GIS without a person checking it first.**

## What it does

1. Cuts a frame from the video every N seconds.
2. Reads the camera's GPS track, removes bad GPS points, and works out which direction the truck was heading at each frame.
3. Runs YOLO sign detection on each frame.
4. Estimates each sign's distance (depth model) and compass bearing, then places it on the map.
5. Groups sightings of the same sign across frames, and sorts them into "likely" and "review" tiers.
6. Builds a review spreadsheet (`review.xlsx`) with a picture, drop-downs, a map link and a sign-catalog match for each group.
7. After a person reviews the sheet, writes a CSV for GIS with only the checked signs (`gis_export.csv`), plus a second file listing what was left out and why.
8. A second, older mode builds training pictures from Google Street View (see "Street View mode" below).

## Two ways to run it

- **In Google Colab (for most people).** Open `notebooks/sign_detection.ipynb`. See "Run it in Google Colab" below.
- **On your own computer (for development).** See "Setup" and Steps 1 to 4.

## Before you run a new video

A video only runs if it passes three checks. The run stops at the start, with a message, if one fails.

1. **The camera setup must be one the code knows.** Right now that is HERO10 Black (Linear, HS High) and HERO9 Black (Wide, HS EIS). See "Camera settings".
2. **The video's exact file name must have a row in `clip_settings.csv`** with the camera direction. See "Camera settings".
3. **The video needs a usable GPS track** (the camera must have had a satellite lock). Without it, the run stops, because signs cannot be placed.

`notebooks/video_audit.ipynb` checks a whole folder of videos against these rules without running any detection. It also reports each video's length, GPS coverage, a rough run time, and saves a picture from near the start of each video. Its "gps_jumps" column is not reliable (the thresholds in `gps_quality.py` are placeholders), so ignore it.

## Setup (on your own computer)

Create a Python virtual environment (developed on Python 3.12). Install in this order:

```
pip install torch==2.9.1 torchvision==0.24.1 --index-url https://download.pytorch.org/whl/cpu
pip install paddlepaddle==3.3.1
pip install -r requirements.txt
```

Install ExifTool (https://exiftool.org) so the `exiftool` command works in your terminal. It reads GPS and camera settings from GoPro video.

Put YOLO model files (`.pt`) in a folder. Model files are not in this repo. By default the code uses every `.pt` file directly inside `models/`.

## Step 1: Run it on a GoPro clip

```
python run_gopro_tests.py "path/to/clip.MP4" [models_dir] [imgsz] [interval]
```

- `models_dir` is optional. Use it to run one model by itself, for example `models/models_run_g`.
- `imgsz` is optional. It is the size YOLO shrinks each frame to. Bigger sizes find more small signs but are slower. **1920 is the size the notebook uses** (see Status for why).
- `interval` is optional. Seconds between frames (default 2).

Example:

```
python run_gopro_tests.py "$HOME/clips/clip.MP4" models/models_run_g 1920 2
```

Each run saves to its own folder, so runs never overwrite each other:

```
runs/<clip>_<date>_<time>/
    frames/              cut frames and gps_diagnostic.csv
    detections/          pictures with boxes drawn
    crops/               sign crops used for text reading
    signs.csv            output in the GIS field format
    debug_detections.csv every detection with confidence and bearing
```

Run time on the development computer (CPU only) is roughly 1.5 to 2 times the video length at 1920. For example, a 2 min 40 s clip took about 235 s.

## Step 2: Group sightings and build the review sheet

```
RUN=$(ls -dt runs/* | head -1)       # the newest run folder
python make_review.py $RUN 2         # 2 = the interval you used in step 1
python make_review_xlsx.py $RUN
```

`make_review.py` (uses `group_detections.py`) joins sightings of the same sign and writes `review.csv`. The rules and thresholds are at the top of `group_detections.py`. All of them are starting guesses, tuned on a few signs:

- Same class name, never twice in one frame, within a few frame intervals.
- If both sightings have a trusted position (sign closer than 45 m), they must be near each other.
- **likely:** seen in 2 or more frames with best confidence of at least 0.4.
- **review:** everything else with best confidence of at least 0.25.
- Under 0.25 is dropped.

`make_review_xlsx.py` writes `review.xlsx` in the run folder. For each group it shows the best picture, the model's name and confidence, a **Decision** drop-down (correct, wrong name, not a sign, can't tell; blank means not reviewed yet), a **Correct name** drop-down of the model's classes, a Google Maps pin link and an Apple Maps link (or "needs location"), and the sign-catalog match. A "How to review" tab explains each column.

## Step 3: Sign catalog lookup

Stock numbers and MUTCD codes come from files that are not in this repo. Build the lookup once:

```
python make_lookup.py
```

It reads these files and writes `sign_lookup.csv`:

| File | Where it is expected |
|---|---|
| Class map (detector class name to catalog stock numbers) | `~/ladot-virtual-drive/clips/class_map_v3_proposed.csv` |
| Master sign catalog (only the **Main Sign List** tab is used) | `~/ladot-virtual-drive/Elane-Merged Master Sign Catalog - Revised 2025.10.29.xlsx` (or pass another path as the first argument) |
| Class list | `~/Google-Virtual-Drive/uncomitted/label_config_G.xml` |
| **Output** | `~/ladot-virtual-drive/sign_lookup.csv` |

The rules are deliberately cautious. The lookup never guesses between several stock numbers:

- If exactly one stock number applies, it is filled in.
- If a few apply, they are listed as options for the reviewer to choose from the picture.
- Signs whose stock number depends on text printed on the sign (hourly parking, street cleaning and tow-away schedules, speed limits) are left blank for the reviewer.
- A stock number not found in the catalog is shown as "not in master catalog", and no description is invented.
- Some classes are marked "assumed - review" until someone confirms them.

## Step 4: Export the reviewed sheet for GIS

Review `review.xlsx` (open it in Google Sheets), download it as `.xlsx`, and put it back in the run folder as `review.xlsx`. Then:

```
python export_reviewed.py $RUN
```

This writes two files in the run folder:

- `gis_export.csv`: rows marked **correct** or **wrong name** that have a location. For wrong-name rows the corrected name is used to look up the stock number.
- `not_exported.csv`: everything else, with a reason (not a sign, can't tell, not reviewed, needs location, and so on).

The script reads the sheet named `review` by its column headers, so moving a column does not break it.

## Run it in Google Colab

`notebooks/sign_detection.ipynb` runs steps 1 to 4 in Colab. The code in it is hidden, and each step has one line of instructions. Videos and review folders are chosen from drop-down lists, so nobody has to type a file name.

**How the folders are arranged**

```
LADOT Sign Detection/                    shared, view-only for users
    sign_detection.ipynb
    models/models_run_g/best.pt
    config/
        label_config_G.xml
        sign_lookup.csv
        Elane-Merged Master Sign Catalog - Revised 2025.10.29.xlsx

LADOT Sign Detection - My Work/          made automatically in each person's own Drive
    clips/                               put your videos here
    reviews/                             one folder per run, with review.xlsx and pictures
    exports/                             GIS CSV files
    audit/                               output of the audit notebook
```

The model and settings are read from the shared folder, so a fix reaches everyone. Each person's videos and results stay in their own folder, so runs never mix.

**First time:** in Google Drive, right-click the shared folder, choose Organize, Add shortcut, and put it in My Drive. Then press play on each step in order.

**Each time:**

1. Connect to Drive (also makes your own folder the first time).
2. Set up the tools (a few minutes). This installs the tools and **downloads the code from GitHub (`master`)**, so any code or data change, such as a new row in `clip_settings.csv`, must be pushed before it takes effect.
3. Choose your video.
4. Process the video. This builds the review sheet.
5. Review the sheet in Google Sheets (open `review.xlsx` with Google Sheets). Changes save to the same file, so no download or upload is needed.
6. Choose the sheet you reviewed.
7. Make the GIS file.

To run another video, pick it in the Step 3 drop-down and run Step 4 again. If Colab disconnects, run Steps 1 to 3 again.

**Speed.** Colab's regular (CPU) setting takes about 3.4 times the video length (a 2 min 39 s clip took about 9 minutes). Frame cutting was a third of that. A GPU runtime has not been tried.

**Testing so far.** The notebook was run from start to finish on a second Google account with view-only access, on one clip.

## Camera settings

Two files control this, and both must cover the clip.

**`camera.py` holds the field of view (HFOV).** It looks up the camera model, lens setting and stabilization read from the video. If it finds a combination it does not know, it stops with a message instead of guessing. Add new cameras only after checking GoPro's official field-of-view table. The HERO9 entry assumes HyperSmooth is on, and that assumption still needs verifying.

**`clip_settings.csv` holds the camera direction for each clip.** It has three columns: `clip,yaw_deg,status`. `yaw_deg` is how many degrees the camera is turned from the direction the truck is travelling (0 means looking straight down the road). `status` is `assumed` (entered by eye, not measured) or `unknown` (the clip is refused). The clip name must match the file name exactly. To add a clip, add a line such as:

```
MyStreet_AveA_to_AveB.MP4,0,assumed
```

Make sure the file ends with a blank line before you append, or the new line will join the last one. All current rows are `assumed`.

## GPS handling

GoPro GPS is unreliable when the camera has no satellite lock. The pipeline removes points with no lock, and points that moved far more than the camera's own speed says they should have. Removed points are listed in `gps_diagnostic.csv`. A frame with no trusted GPS is still checked for signs, but its location is left blank for a person to review. The thresholds in `gps_quality.py` are placeholders based on two clips.

## Output format

`signs.csv` (step 1) uses the GIS team's field names. The pipeline fills x, y and sign type there.

`gis_export.csv` (step 4) is the reviewed version. Its columns are: `sign_name`, `lat`, `lon`, `stock_number`, `mutcd_code`, `catalog_description`, `catalog_status`, `candidates`, `confidence`, `tier`, `times_seen`, `group_id`, `name_changed`, `source_run`. Other GIS fields (text, arrow, streets, condition) are not filled in.

## Tests

```
python -m pytest -q
```

170 tests passed at the time of writing.

## Street View mode (older)

`csv_drive` and `drive_route` in `drive.py` build pictures from Google Street View. They need an API key in `secrets.txt` and, for Google Sheets, service-account credentials in `credentials.json`. Keep both files out of git. These modes have not been run since the GoPro work began.

## Status

Treat every detection as a proposal for a person to check.

**What has not been checked**

- Sign locations are estimates from GPS plus depth and can be off.
- Depth estimates have not been checked against measured distances.
- The export has not been checked against what the GIS layer expects (field names, coordinate system).

**Not done yet (ideas for next steps)**

- Cutting each frame into tiles (SAHI) to find small signs. Not tried.
- Reviewed sheets do not feed back into training. A script to turn reviewed rows into training labels does not exist. When building it: do not train on frames from the test-set videos, label every sign in a frame you use, and use "not a sign" boxes as background examples.
- OCR is not part of the pipeline.

## Not in this repo

Sign images, trained model files, the sign catalog, the class map, the sign lookup, city video and exported GIS data are not included.