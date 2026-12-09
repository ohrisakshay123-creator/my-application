# Vanlore Wildlife Studio

A desktop-first, local browser workspace for planning Hindi wildlife documentaries. This first build uses plain HTML, CSS, and JavaScript, so it needs no package install, account, server, or paid API.

## Run the app

1. Serve the `outputs` folder with a local static web server (recommended), then open it in a current desktop browser.
2. Keep using the same browser profile and exact local address. Browser storage is origin-specific; `localhost` and `127.0.0.1` have separate data. Storage for directly opened `file:` pages varies by browser.
3. Projects and notes use that browser origin's `localStorage`; export project data regularly as a backup. This version has no import/restore button.
4. To reset the demo, clear the site's local storage in browser settings. This permanently clears the locally saved project data.

Optional local server examples:

```powershell
cd outputs
py -m http.server 8000
```

Then open `http://localhost:8000`.

### Mobile check

Use the browser's responsive device mode at **360px**, **390px**, and **430px** wide. Check the hamburger drawer, tap each navigation item, open/close the project and help dialogs, and visit Documentaries, Research, Script, Scene planner, Media library, Narration, Video assembly, and YouTube & SEO. Confirm there is no page-level horizontal scroll; the project table and forms should fit the viewport. The same checks can be repeated in Android Chrome or iOS Safari against the deployed HTTPS site.

## Deploy to Netlify

This is a static site and has no build step or paid service dependency.

### Drag-and-drop

1. Open Netlify's manual deploy page and drag the complete `outputs` folder into the deploy area.
2. The folder must contain `index.html`, `app.js`, `styles.css`, `responsive.css`, `assets/`, and `netlify.toml`.
3. Open the generated HTTPS site and test the navigation, create-project dialog, images, media picker, and exports.

### Git or Netlify CLI

Set the Netlify base directory to `outputs`. Leave the build command empty and use `.` as the publish directory. With Netlify CLI from the workspace root, deploy the folder with `netlify deploy --dir outputs`; use `--prod` only when you intend to replace the live site.

Netlify serves the bundled wildlife artwork from `assets/` using paths relative to `index.html`. No remote image host is required. User project data stays in each visitor's browser and does not sync between devices.

## Build stages and hands-on checks

### Stage 1 — documentary workspace

The dashboard, topic manager, new-project form, search, stage filter, and browser-local saving are ready.

**Check it:** Create a documentary with a title, species, region, and story angle. Confirm it appears in Documentaries, search by its species, filter by Research, refresh the page, and confirm it remains. Open **Export project data** to download a backup.

### Stage 2 — research, Hindi script, scenes, and media

Add source links or field notes, generate and edit a Hindi first draft, add chapters with scene notes, and organize media for a project. Image thumbnails are resized and saved locally in the browser; original files are not uploaded.

**Check it:** Add a URL and a field note under Research & sources, then export the source JSON. In Hindi script, generate a first draft, change a line, export the text, then refresh and confirm it is saved. Add two chapters, export the storyboard JSON, and check the planned runtime. Add or drop an image under Media library; confirm the resized preview appears and remains after refresh. Add a video/audio file to index its name and metadata. Original media bytes are not uploaded or copied by this version.

### Stage 3 — narration, FFmpeg plan, and YouTube copy

Prepare a voice-ready text download, generate an FFmpeg command template for local clips, and draft a Hindi YouTube title, description, and search phrases.

**Check it:** Edit and download the narration copy. In Video assembly, enter one local clip path per line, generate the command, and inspect the output path and settings before using it. Save the listed paths as `clips.txt` beside the command, create the output folder, and run only after checking that FFmpeg is installed and each input exists. In YouTube & SEO, draft the upload copy, refresh to confirm it persists, then export it.

## Current integration boundaries

- No AI, narration, image, video, analytics, or YouTube API is connected. No paid service is called.
- The Hindi script and SEO drafts are local templates based on the project brief; verify research claims before publication.
- Media library stores image thumbnails, filenames, and basic metadata in the browser, not original audio or video files.
- FFmpeg assembly prepares a command and clip-list text for you to review and run locally. It does not execute FFmpeg; source clips must have compatible streams for concat demuxing.
- **Export project data** backs up every project; **Export project JSON** backs up the selected project, including its research, script, scenes, SEO, and assembly settings. Exports cannot be imported in this version.
- Direct exports are also available for research sources, storyboards, script text, narration copy, and YouTube upload copy.
- The bundled wildlife illustrations use local SVG files and include an image-error fallback, so the core project imagery does not rely on third-party image URLs.
- The layout uses a mobile drawer and stacks the dashboard and production panels on narrow screens; all navigation actions remain available from the menu button.
