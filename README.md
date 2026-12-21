# Jeet Prosad Mandal

[Visit the website](https://jpm5109.github.io/) · [Open the local editor](https://jpm5109.github.io/#edit)

An interactive portfolio featuring AirPulse AI, VaultChat and Weather System. All styles, artwork, project descriptions and forecast data live in `index.html`. No build, server or API key is required.

## Updating the portfolio

1. Open `index.html` in a browser and append `#edit` to the address. You can also add `#edit` to the published site’s URL.
2. Edit your profile, add projects or update your social links. For a new project, supply its public URL and add optional search terms for the question box.
3. Preview the changes, then download the HTML. Changes in the local editor do not affect the public site.
4. Replace the root `index.html` in this repository with the exported file and commit it to the publishing branch.

The `profile` object near the start of the script is also editable by hand. All profile fields are public. Keep personal notes and credentials out of this file.

## How it works

The question box matches words and project names locally and displays answers from the portfolio. Speech output uses the browser’s built-in voice. If you opt into microphone input, your browser may send audio to its transcription service. Typed questions work without speech support.

The interactive AirPulse chart uses the [123 historical test dates](https://github.com/jpm5109/AirPulse-AI/blob/main/reports/phase3/test_predictions.csv) for Kolkata from March 1 through July 1, 2020. Predictions are rounded to two decimals. AirPulse AI was built by Jeet Prosad Mandal and Ashif Anowar.

## Hosting

For GitHub Pages, use **Settings → Pages → Deploy from a branch**, then select the branch containing `index.html` and **/ (root)**. After the Pages build completes, GitHub shows the published URL.
