# Henryville

A 3D island village portfolio for Dr. Henry Yu. Each building opens a section of the CV, the workshop on the town square links to yumadeit.org, where every site and tool Henry has built lives, and Frog Baby walks visitors around.

## Files

- `index.html` : the whole page (village, CV content, tour)
- `pd/` : slide decks shown in the PD Lab (AI Professional Development building)
- `assets/henry.jpg` : portrait in the About panel
- `assets/frogbaby.jpg` : Frog Baby character sheet in the guide panel
- `assets/og-image.jpg` : the preview card shown when the link is shared
- `assets/favicon-32.png`, `icon-192.png`, `favicon.ico`, `apple-touch-icon.png` : browser tab and home screen icons
- `for-meshy/` : front, side, and back views of Frog Baby for making a 3D model. You do not need to upload this folder to GitHub.

## Publish on GitHub Pages

1. Create a public repository named `Henryville`.
2. Upload everything in this folder (keep the `assets` folder).
3. Settings, then Pages. Deploy from a branch, `main`, `/ (root)`, Save.
4. The site goes live at `https://hyeonhoyu.github.io/Henryville/`.

If you use a different repository name, open `index.html` and change the two `og:` URLs near the top so the share preview still works.

## Features

- Take the tour: Frog Baby walks through ten stops with a speech bubble at each.
- Night and Day: switches the lighting. Windows, street lamps, and stars light up at night. The choice is remembered.
- Sound: off by default. Turn it on for cardinal chirps, the bell tower, the scramble crossing signal, and soft clicks. All sounds are made in the browser, so there are no audio files.

## Editing content

Near the top of the script in `index.html`:

- `YUMADEIT` : the yumadeit.org link and request form link used by the town square workshop
- `PUBS` : publications
- `PLACES` : text for every building panel
- `TOUR` : the stops and what Frog Baby says at each one
- `PD_WORKSHOPS` : every AI workshop and PD session in the PD Lab, newest first, grouped by academic year (`year`). Each has a date, title, host, audience, and an optional description. To show slides inside the panel, put the deck's HTML file in the `pd` folder and add `file:"pd/name.html"`. A series can list its sessions in `parts`.
- `PD_SERIES` : the AI Now lecture series in the PD Lab, organized by season (Season 1 and Season 2, eight episodes each). Visitors switch seasons with tabs. Put each episode's HTML file in the `pd` folder and add it to that season's `episodes` with its number, title, description, and `file`. An episode without `file` shows as Coming soon. To start Season 3, copy a season block and change its name and description.
- `PD_TOOLS` : classroom tools in the PD Lab (Group Maker). Put the tool's HTML file in the `pd` folder and set `file`; visitors can try it in the panel or open it full screen.
- `PD_EXTRAS` : ongoing PD projects and resource sites shown at the bottom of the PD Lab.
- `SHORTS` : the AI News Shorts playlist delivered to the Mailbox next to the Quad. It plays in a tall Shorts player with every Short listed below it. Add Shorts to the playlist on YouTube and they appear on the site automatically.
- `PLAYLISTS` : the YouTube playlists shown in the Cinema, in order (Research, LessonHook, then Teaching). Each one gets its own player with every video listed below it as thumbnails. Add videos to a playlist on YouTube and they appear on the site automatically. To add another playlist, add a line with a title and the part after `list=` in its link.

## Adding a real 3D Frog Baby

1. Go to Meshy (meshy.ai) or Tripo (tripo3d.ai) and choose Image to 3D.
2. Upload `for-meshy/frogbaby-front.png`. If the tool offers multi-view input, also add the side and back images.
3. Optional: use the tool's auto rigging and add a walking animation and an idle animation. The page plays any animation whose name contains "walk" while Frog Baby moves, and "idle" while standing still.
4. Download as GLB, ideally under 10 MB, and save it as `assets/frogbaby.glb`.
5. Upload it to GitHub. The page finds it, scales it, and replaces the built-in Frog Baby.

If the model faces the wrong way, open `index.html`, find `FROG_MODEL`, and change `turn:0` to `turn:Math.PI`. Change `height` to make it bigger or smaller.
