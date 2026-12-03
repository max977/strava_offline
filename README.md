# Strava Offline Dashboard

A powerful, self-contained web application for analyzing your Strava activities offline. Upload your activity data and GPX route files to visualize performance metrics, track personal bests, explore your activity routes on an interactive map, and export your filtered data as CSV.

## Features

✨ **Core Features**
- 📊 Real-time activity analysis and statistics
- 🗺️ Interactive route visualization with OpenStreetMap integration
- 🏃 Support for multiple activity types (Runs, Rides, Swims)
- 🎯 Personal best tracking (fastest speed, longest distance per activity type)
- 📈 Monthly and yearly performance analytics with interactive charts

🔧 **Advanced Features**
- 📅 Flexible filtering by date range, activity type, and duration
- 🧪 **Use Demo Data** - one click loads 259 sample activities (2023-2026) with illustrative routes, so you can explore without a Strava export
- 🎨 **Color themes** - six built-in themes (two dark) plus a custom accent color picker, remembered between visits
- 🎯 **Monthly goal tracking** - set distance, activity-count and time targets (overall or per sport), see progress and pace, and review the last 12 months
- 📤 **Export filtered data as CSV** - download exactly the activities you are currently viewing
- 📊 Interactive charts with hover tooltips (Distance, Activities, Type Distribution, Speed)
- 🖱️ Click on monthly/yearly charts to filter entire dashboard in real-time
- 🎨 Beautiful, responsive UI with dark/light mode support
- 🔐 100% offline - no data leaves your device
- ⚡ Fast performance with GPX.GZ decompression support

## Getting Started

### Prerequisites

No installation required! This is a single-file HTML application that runs entirely in your web browser.

**Requirements:**
- Modern web browser (Chrome, Firefox, Safari, Edge)
- Your Strava data export files (CSV + GPX folder)

### How to Run

1. **Download the Dashboard**
   ```bash
   # Clone or download the repository
   git clone https://github.com/max977/strava_offline.git
   cd strava_offline
   ```

2. **Open in Browser**
   - Double-click `strava_offline.html` to open it directly in your browser, OR
   - Serve it locally using Python:
     ```bash
     # Python 3
     python -m http.server 8000
     # Then visit http://localhost:8000
     ```

3. **Export Your Strava Data**
   - Go to [Strava Settings → Data](https://www.strava.com/settings/profile)
   - Click "Get Your Strava Data"
   - Download your export (includes `activities.csv` and `activities/` folder with GPX files)

## How to Use

### Step 1: Load Your Data

**Just exploring?** Click **"Use Demo Data"** next to "Load & Analyze" to fill the dashboard with sample activities instantly. Routes for demo activities are generated for illustration (they don't follow real roads). The same sample is available as `sample_activities.csv` if you want to try the normal CSV upload.

**With your own data:**

1. Open the dashboard in your browser
2. Click **"Activities CSV"** button and select your `activities.csv` file
3. Click **"GPX Folder"** button and select the `activities` folder containing your route files
4. Click **"Load & Analyze"** button
5. Wait for processing (displays route count and any skipped .fit.gz files)

**Note:** The dashboard supports `.gpx` and `.gpx.gz` files. Binary `.fit.gz` files require conversion to GPX format first (use tools like [FIT to GPX converter](https://www.gpsvisualizer.com/convert_input)).

### Step 2: Explore Your Activities

#### View Recent Activities
- Browse your activities in the **"Recent Activities"** section
- Activities are sorted by date (newest first)
- Each activity shows: name, date, distance, duration, and average speed
- Click any activity to display its route on the map

#### View Route on Map
- The interactive map displays your activity routes
- Different colors for different activity types:
  - 🔴 **Red** = Running
  - 🟠 **Orange** = Cycling
  - 🔵 **Blue** = Swimming
- Click an activity to center and zoom to its route

#### Check Personal Bests
- **Personal Bests** section shows:
  - Fastest speed for each activity type
  - Longest distance for each activity type
- Click any personal best card to jump to that activity on the map
- Cards highlight on hover showing they're clickable

### Step 3: Analyze Performance with Filters

#### Basic Filters
- **Activity Type:** Filter to Runs, Rides, or Swims
- **From Date:** Set start date (all before this date excluded)
- **To Date:** Set end date (all after this date excluded)
- **Min Duration:** Filter activities shorter than specified duration

All filters update in real-time - statistics, activities list, and charts refresh instantly.

Below the filter controls you'll find the **Export Filtered CSV** button, which saves whatever the current filters leave visible (see [Step 5](#step-5-export-filtered-data-as-csv)).

### Step 4: View Performance Analytics

#### Monthly Performance Charts
- **Monthly Distance:** Bar chart showing total distance per month
- **Monthly Activities:** Line chart showing activity count trends
- **Activity Type Distribution:** Doughnut chart showing run/ride/swim breakdown
- **Monthly Average Speed:** Radar chart showing speed variations

**Interactive Feature:** Click any bar or point on the first three monthly charts to filter the entire dashboard to just that month. A blue border highlights the selected month.

#### Yearly Performance Charts
- **Yearly Distance:** Total distance per year
- **Yearly Activities:** Activity count per year
- **Yearly Type Breakdown:** Stacked bar chart comparing activity types across years
- **Yearly Average Speed:** Speed trends across years

**Interactive Feature:** Click any bar or point on the first three yearly charts to filter to just that year.

#### Monthly Goals
The **Monthly Goals** card sits below Personal Bests.

1. Pick a month (defaults to your most recent month with data).
2. Enter targets in the table: **Distance (km)**, **Activities** and **Time (h)**, for all sports combined or for a single sport. Leave a box blank for no goal.
3. Watch the progress bars. For the current calendar month, a marker shows where you'd be on an even pace and each goal is labelled *Ahead of pace*, *On pace* or *Behind pace*. Past months show *Goal met* or *Missed*.
4. Use the dropdown above the chart to see the last 12 months against a goal (green bars = goal met, dashed line = target).
5. Not sure what to aim for? Click **Suggest goals** to set targets about 10% above your average of the last 3 months.

Goals always use *all* loaded activities, so the type, date and chart filters don't change them. Your target numbers are saved in your browser (localStorage) so they're still there next time. Your activity data is never saved. If your browser blocks storage, goals still work until you close the tab.

#### Overview Statistics
- **Total Activities:** Number of activities in current filter
- **Total Distance:** Combined distance of all activities
- **Total Time:** Combined duration of all activities
- Activity-specific cards showing counts and distances per type

### Step 5: Export Filtered Data as CSV

Once your data is loaded and filtered the way you want, you can download it as a CSV file for use in Excel, Google Sheets, Python/pandas, R, or any other tool.

1. Load your data (Step 1)
2. Set any filters you want: activity type, date range, minimum duration, or click a month/year chart to filter
3. Click the **"Export Filtered CSV"** button in the Filters section
4. Your browser downloads `strava_filtered_activities_YYYY-MM-DD.csv` (the date is the day you export)

#### What gets exported
- **Exactly what you see:** the export contains the same activities that drive the stats, charts, and activities list. Change a filter and the export changes with it.
- **No filters set:** all loaded activities are exported.
- **All original columns:** every column from your imported Strava CSV is kept, in the original order, not just the fields shown in the dashboard.
- **Sort order:** rows follow the dashboard's current order (newest first once the activities list has been displayed).
- **Safe formatting:** values containing commas, quotes, or line breaks (e.g. activity names or descriptions) are properly quoted, so the file re-imports cleanly.
- **Excel-friendly:** the file is UTF-8 with a byte-order mark, so accented characters and emoji in activity names display correctly in Excel.

#### Good to know
- If no activities match your filters (or no data is loaded yet), you'll see an error message and no file is created.
- The export is generated entirely in your browser. Nothing is uploaded anywhere.
- Strava's export contains a few repeated column names (for example, more than one `Elapsed Time` column). The dashboard's CSV reader keeps the last column for each repeated name, so those columns appear once in the exported file.
- Distances in the export are in the same units as your original Strava file (meters), not the kilometers shown in the dashboard.
- Only activity rows are exported. GPX route data is not included.

#### Everything else stays live
All data is calculated from your filtered activities:
- Statistics update when filters change
- Charts reflect filtered data in real-time
- Personal bests recalculate based on current filters
- No data is stored or transmitted

## Customize the Look

Click the **Theme** button in the top-right of the header to open the theme picker.

- **Presets:** Classic, Midnight (dark), Graphite (dark), Forest, Sunset and Violet. Dark themes also darken the map tiles and chart text so everything stays readable.
- **Custom accent color:** pick any color with the color box. It recolors buttons, highlights and the distance charts on top of the current theme. Text on buttons switches between light and dark automatically so it stays legible, even on a bright yellow accent.
- **Reset:** click **Reset** to return to the theme's own accent. Choosing a preset also clears any custom accent.
- **Remembered:** your choice is saved in this browser (localStorage) and applied on your next visit. Nothing else about you is stored. If your browser blocks storage, the theme still works until you close the tab.

Activity colors (red = run, orange = ride, blue = swim) stay the same in every theme so routes and charts remain easy to read.

## File Format Requirements

### Activities CSV
Expected columns (from Strava export):
```
Activity Date, Activity Type, Activity Name, Distance, Elapsed Time, Moving Time, Filename
```

**Example:**
```
2025-01-15, Run, Morning 5K, 5042, 1847, 1800, activities/14380243710.gpx.gz
2025-01-14, Ride, Evening Commute, 12500, 2400, 2350, activities/14380243711.gpx.gz
```

### GPX Files
Supported formats:
- `.gpx` - Standard uncompressed GPX files
- `.gpx.gz` - Gzip-compressed GPX files (automatically decompressed)
- `.fit.gz` - Garmin binary format (not supported, requires conversion)

The dashboard automatically decompresses `.gpx.gz` files during loading.

## Tips & Tricks

### Optimize Performance
- For large datasets (1000+ activities), filtering by date range first speeds up analysis
- Charts are cached and only rebuild when filters change

### Analyze Trends
1. Click on monthly charts to focus on specific months
2. Compare monthly patterns across years using yearly charts
3. Use the type filter to analyze one activity type separately

### Find Specific Activities
1. Use date filters to narrow down the time period
2. Filter by activity type (Run, Ride, or Swim)
3. Use duration filter to find longer/shorter activities
4. Scroll through the activities list or click to view on map

### Build Custom Datasets with Export
- Filter to a single sport and year, then export to get a ready-made dataset for your own analysis
- Export a few different filtered views (e.g. each year's runs) and compare them side by side in a spreadsheet
- Use the export to back up a subset of your history or share just the relevant activities with a coach

### Troubleshooting

**"Route data not available"**
- The GPX file might not have been selected
- File might be corrupted or in wrong format
- Try re-selecting the GPX folder

**Charts not updating**
- Try refreshing the page and reloading data
- Check browser console for errors (F12)

**Slow performance**
- Close other browser tabs
- Try with a smaller date range first
- Check your internet (map tiles are loaded online)

**Missing routes on map**
- Ensure you selected the activities folder containing GPX files
- Some GPX files may be corrupted (dashboard skips these)
- Check the loaded routes count in the toast message

**"No filtered activities to export"**
- Load your data first using **Load & Analyze**
- Your current filters may be excluding everything. Widen the date range, set the type back to "All Activities", or lower the minimum duration

**CSV download doesn't start**
- Check whether your browser is blocking downloads from the page and allow it
- If you opened the file from a restricted location, try serving it locally (see [How to Run](#how-to-run))
- Look in your browser's default Downloads folder for `strava_filtered_activities_*.csv`

**Exported file looks wrong in Excel**
- Use **Data → From Text/CSV** and choose UTF-8 if special characters appear garbled
- Excel may display long numbers or dates differently than the raw values; check the cell format

## Browser Compatibility

✅ **Fully Supported**
- Chrome/Chromium (88+)
- Firefox (87+)
- Safari (14+)
- Edge (88+)

⚠️ **Requires Modern Browser Features**
- ES6 JavaScript support
- File API access
- Blob and download support (used for CSV export)
- LocalStorage (optional, not required)
- Geolocation (optional, only for map centering)

## Technical Details

### Architecture
- **Single-file HTML application** - No build process or dependencies
- **External libraries:** Leaflet (mapping), Chart.js (analytics), Pako (GZ decompression)
- **Data processing:** All calculations happen in-browser
- **Storage:** Activity data is never stored (cleared on page refresh). Only your monthly goal targets and theme choice are saved in localStorage

### Performance
- CSV parsing: Custom parser handles quoted values
- GPX parsing: DOM-based XML parser
- Chart rendering: Chart.js with responsive design
- Map rendering: Leaflet with OpenStreetMap tiles

### CSV Export
- Built from the in-memory list of currently filtered activities
- Fields are escaped per standard CSV rules (quotes doubled, fields with commas, quotes, or newlines wrapped in quotes)
- Created as a UTF-8 Blob (with BOM) and downloaded through a temporary object URL that is released immediately afterwards, so no data leaves the browser

### Data Privacy
- **100% Offline:** No server communication
- **No tracking:** No analytics or telemetry
- **Local processing:** All calculations on your device
- **No activity storage:** Activity data is cleared when you close the browser. Only your goal targets (plain numbers) and your theme choice are saved locally in your browser
- **Exports stay local:** exported CSV files are saved directly to your device

## Keyboard Shortcuts

- `F12` - Open developer console (for debugging)
- `Ctrl+A` (or `Cmd+A` on Mac) - Select all text

## Known Limitations

1. **Limited export options** - You can export filtered activities as CSV, but not charts, route data (GPX), or other formats (screenshots or browser tools can capture charts)
2. **No persistent activity storage** - Data resets on page refresh (only goal targets and your theme choice persist)
3. **Map tiles require internet** - Route display needs OpenStreetMap connection
4. **.fit.gz not supported** - Must convert Garmin FIT files to GPX first
5. **CSV must be from Strava** - Custom CSVs require the correct column names
6. **Repeated CSV column names** - Duplicate headers in the Strava export collapse into one column (the last value wins)

## Contributing

Found a bug or have a feature request? 

1. Check existing [GitHub Issues](https://github.com/yourusername/strava-offline-dashboard/issues)
2. Create a new issue with:
   - Description of the problem
   - Steps to reproduce
   - Browser and OS version
   - Screenshot if relevant

## Future Enhancements

🚀 Potential features for future versions:
- Segment analysis and comparisons
- Elevation profile graphs
- Multi-language support
- PWA offline support
- Additional export formats (e.g. JSON, or filtered GPX bundles)

## License

MIT License - Feel free to use, modify, and distribute

## Credits

**Built with:**
- [Leaflet](https://leafletjs.com/) - Interactive mapping
- [Chart.js](https://www.chartjs.org/) - Data visualization
- [Pako](https://github.com/nodeca/pako) - GZ decompression
- [FontAwesome](https://fontawesome.com/) - Icons
- [OpenStreetMap](https://www.openstreetmap.org/) - Map tiles

## Support

For issues, questions, or suggestions:
1. Check this README thoroughly
2. Search existing GitHub issues
3. Create a new issue with detailed information
4. Include browser console errors (F12 → Console tab)

---

**Happy analyzing! 🏃🚴🏊**

Built with ❤️ for the fitness tracking community
