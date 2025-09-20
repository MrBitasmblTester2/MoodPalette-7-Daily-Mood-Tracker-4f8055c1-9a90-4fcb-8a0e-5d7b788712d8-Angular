# MoodPalette-7-Daily-Mood-Tracker-4f8055c1-9a90-4fcb-8a0e-5d7b788712d8-Angular

A simple and visually appealing web app that allows users to log their daily moods and view them as a colorful calendar heatmap.

## Tech Stack
- Angular

## Requirements
- Mood selection interface (Hint: Use emoji or color buttons for mood selection)
- Calendar heatmap display (Hint: Map moods to colors and show them on a monthly grid)
- Local storage persistence (Hint: Save moods locally so data stays after refresh)

## Installation
1. Ensure you have Node.js (>=12.x) and npm installed.
2. Install Angular CLI globally if not already installed:
   bash
   npm install -g @angular/cli
   
3. Clone this repository:
   bash
   git clone https://github.com/yourusername/MoodPalette-7-Daily-Mood-Tracker-4f8055c1-9a90-4fcb-8a0e-5d7b788712d8-Angular.git
   cd MoodPalette-7-Daily-Mood-Tracker-4f8055c1-9a90-4fcb-8a0e-5d7b788712d8-Angular
   
4. Install project dependencies:
   bash
   npm install
   
5. Start the development server:
   bash
   ng serve --open
   

## Usage
1. After running `ng serve`, navigate to `http://localhost:4200` in your browser.
2. Click on any date in the calendar grid to open the mood selector.
3. Choose an emoji or color that best represents your mood for that day.
4. View your mood entries visualized on the calendar as a colored heatmap.
5. Refresh the page to confirm that your moods are persisted in local storage.

## Implementation Steps
1. Scaffold a new Angular project:
   bash
   ng new mood-tracker-app --style=scss --routing=false
   
2. Define a `Mood` interface under `src/app/models/mood.model.ts` to represent date and mood data.
3. Generate two components:
   - `MoodSelectorComponent` for picking and storing moods.
   - `HeatmapComponent` for rendering the monthly calendar heatmap.
4. Create a `MoodService` in `src/app/services/mood.service.ts` to handle saving and retrieving moods using `localStorage`.
5. Implement `MoodSelectorComponent`:
   - Display a palette of emojis or colored buttons.
   - On selection, call `MoodService.saveMood(date, mood)`.
6. Implement `HeatmapComponent`:
   - Load all stored moods from `MoodService.getAllMoods()`.
   - Map each mood to a specific background color.
   - Render a month-view grid, applying colors to each date cell.
7. Update `AppComponent` template to include both selector and heatmap components side by side or in a stacked layout.
8. Style components with SCSS for a clean, responsive UI and define a consistent color scale for moods.
9. Test functionality by adding, editing, and refreshing mood entries to ensure persistence.

(Optional) ## API Endpoints
This project uses localStorage for persistence and does not expose external API endpoints.