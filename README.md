# Nikhil's Sales & Life Planner 2027

A daily planner in a single page: one task board for the day (To do, In progress, Done, with optional times, urgent marks and carry-over), top priorities, a quick to-do, an end-of-day review and call notes, plus Progress, Wellness, Money, Notes and Vision pages.

## Sync

The page reads `firebase-config.js`. With a Firebase config filled in, it shows a sign-in pill at the top: sign in once on each device with the Firebase email and password, and changes sync live. Data is stored in Firestore at `salesPlanners/{uid}`, so each signed-in user has their own copy.

Without a config, the page falls back to syncing through a secret GitHub gist, or keeps everything in the browser.

## Updating

`index.html` is built from the planner's JSX source (React is inlined so it also works offline). Replace `index.html` with a new build to update the site.
