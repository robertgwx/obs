# Station Obs

This version runs on GitHub Pages. The browser retrieves SWOB observations directly from ECCC. A GitHub Actions workflow publishes reports.json alongside the app so Safari can read the aviation reports and 06Z bulletins.

## Setup from an iPhone

1. Save the ZIP in Files and tap it to extract it. Open GitHub in Safari and create a public repository with main as the default branch. Upload index.html to its root. Commit the change.
2. In the repository, open Settings → Pages. Under Build and deployment, set Source to GitHub Actions. Skip the suggested templates.
3. In the repository, use Add file → Create new file. Enter .github/workflows/weather.yml as the full path. Copy the entire contents of workflow.txt into the editor, preserving spaces. Commit to main. If you already pushed the included .github/workflows/weather.yml with Git, skip this step. The .github folder can be hidden in Files.
4. Open Actions → Station Obs and wait for a successful deployment. Use Run workflow if it hasn't started. The first run downloads the day's bulletins and can take several minutes. Open the published URL from the deployment, then use Safari's Share → Add to Home Screen.
5. Search for CYQX, select its card and look under Latest. Check the timestamps. Favourites are device and site specific. Save them again after moving hosts.

Only index.html and .github/workflows/weather.yml are required. The copy in workflow.txt is for phone setup. No API keys or OpenAI services are required. The source and the Pages website are public. Do not upload credentials.

## Reading reports

- Cards show SWOB present weather, including coded automatic observations. No significant weather does not mean clear skies. Missing weather stays unreported. The raw SWOB panel contains the original codes and quality flags. This viewer does not validate sensor quality.
- The Latest tab shows the latest available Canadian METAR or SPECI in the NOAA cache, matched by four-letter station code. A SPECI can replace a routine METAR. Automatic and manual stations sharing that code share the aviation report. Its timestamp can differ from SWOB.
- The daily panel matches the WMO identifier in CWAO SMCN reports for the 24 hours ending at 06Z. It checks the 06, 07 and 08 UTC receipt directories for 06Z reports and prefers corrections. Some stations lack reports or fields. Later arrivals outside those directories are not included. At 06Z a new day starts and values may be unavailable until issued.
- Section 333 supplies high, low and total precipitation. Section 555 supplies snowfall, snow water equivalent and peak wind where available. Peak wind can be mean or gust. The hour is the UTC hour ending, not an exact minute. Trace and zero are distinct. Daily wind uses kt and km/h, daily precipitation mm and snow cm regardless of display settings.
- Refresh reloads the latest published snapshot and the SWOB feed. The workflow requests updates every 15 minutes. GitHub can delay runs or disable schedules after 60 days of repository inactivity. Check Actions → Station Obs if timestamps stop advancing. Re-enable the workflow and run it manually. This viewer is unsuitable for flight planning or safety decisions.

## Sources

Environment and Climate Change Canada, [GeoMet](https://api.weather.gc.ca/), [Datamart](https://dd.weather.gc.ca/today/bulletins/alphanumeric/), [SWOB product guide v8.18, table 6.5.7](https://dd.weather.gc.ca/today/observations/doc/SWOB-ML_Product_User_Guide_v8.18_e.pdf) and [MANOBS 7, sections 12.4, 12.5 and 13.6](https://www.canada.ca/content/dam/eccc/migration/main/manobs/73bc3152-e142-4aee-ac7d-cf30daff9f70/manobs_7e-a19_eng_web.pdf). Contains information licensed under the Open Government Licence – Canada. NOAA Aviation Weather Center [METAR cache](https://aviationweather.gov/data/api/). Independent, unofficial viewer.
