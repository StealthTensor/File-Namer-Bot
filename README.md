# File Namer Bot

A Python script that renames pictures by what is in them, using Google Cloud Vision, and writes the new names into a CSV file. I wrote it for a folder of poster images.

## What it does

- Sends each `.png`, `.jpg` or `.jpeg` in `products/` to Vision's web detection.
- Turns the best guess into a file name, dropping the words "poster", "of", "the", "and", "art" and "print".
- **Copies** the picture to `uploaded_products/` under that name. The original stays.
- Fills the `Name` and `Slug` columns of `products.csv` and saves `products_updated.csv`.

## Run it

You need a Google Cloud project with the Vision API and billing turned on, and a service account key saved as `service-account-key.json` next to the script. Create `uploaded_products/` and `products.csv` first.

```bash
pip install pandas google-cloud-vision
python run_automation.py
```

I checked the file and CSV steps with a stand-in for Vision. The real API was not called.

## Limits

- CSV rows are matched to pictures by order, not by file name. A skipped picture shifts every name after it.
- Two pictures with the same guess get the same file name, so one copy overwrites the other.
- Without `uploaded_products/` every copy fails, but the CSV is still written.
