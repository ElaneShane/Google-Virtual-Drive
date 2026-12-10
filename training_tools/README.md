# Training Tools

These scripts are used to prepare YOLO training datasets.

They are separate from the main GoPro detection pipeline.

## Scripts

- `build_run_c.py` - Builds the Run C dataset.
- `build_run_f.py` - Builds the Run F dataset.
- `build_run_g.py` - Builds the Run G dataset.

## Running

Run these scripts from the repository root using Python's module syntax:

python -m training_tools.build_run_c
python -m training_tools.build_run_f
python -m training_tools.build_run_g

The shared helper modules (ls_to_yolo.py, outside_to_yolo.py,
and run_g_classes.py) remain in the repository root.
Note: These scripts are also copied into the Google Drive
code folder for the Colab training workflow.
