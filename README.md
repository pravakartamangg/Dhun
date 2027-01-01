# Dhun

## Note

The UI design reference was generated with Claude. The code in this repo was written by me while recreating that design to practice HTML and CSS. Song names, artist images and covers are only used as placeholder content for learning.

Dhun is a music app UI I built while learning HTML and CSS.

I used Claude to generate a UI reference and a rough build plan, then recreated the design myself by writing the HTML and CSS by hand. The point of this project was not to make a real music streaming app. I wanted one proper project where I could practice layouts instead of only doing small exercises from tutorials.

No JavaScript, no frameworks. Just 5 HTML pages and one CSS file.

**Live demo:** [View Dhun live](https://dhun-iota.vercel.app/)

## Screenshots

### Home

![Home page](screenshots/home.png)

### Search

![Search page](screenshots/search.png)

### Playlist

![Playlist page](screenshots/playlist.png)

### Artist

![Artist page](screenshots/artist.png)

### Profile

![Profile page](screenshots/profile.png)

## Pages

- **Home** (`index.html`) - filter chips, quick picks, made for you cards and top charts
- **Search** (`search.html`) - search bar, recent searches and browse categories
- **Playlist** (`playlist.html`) - playlist header, actions and a track table
- **Artist** (`artist.html`) - artist banner, popular songs, discography, about section and fans also like
- **Profile** (`profile.html`) - profile header and public playlists

All pages share the same sidebar, topbar and bottom player.

## What I practiced

This project took me a few days and I got stuck on a lot of small things. Main stuff I learned properly while building it:

- Flexbox for rows, stacks and centering things
- CSS Grid for the app shell and card layouts
- `position: relative` and `absolute` for overlays, like the play button on cards and text over the artist banner
- `object-fit: cover` so images crop instead of stretching
- Hover effects with transitions, and a little animation with `@keyframes` - like the playlist cover blur pulse and the liked songs heart fill
- CSS variables for colors
- Selectors like `:first-child`, `:last-child`, `:nth-child()` and `:not()`
- Semantic HTML - `header`, `nav`, `main`, `section`, tables for the track list, and a `dl` for the artist stats
- Small accessibility things like `aria-label`, `aria-current` and visually hidden labels

One lesson that kept repeating: when a CSS rule does nothing, it is usually a typo in the class name. I lost a lot of time to that.

## How to run it

Clone the repo and open `index.html` in your browser. That is it.

```bash
git clone https://github.com/pravakartamangg/Dhun
cd Dhun
```

Or use the Live Server extension in VS Code if you want auto reload while editing.

## Project structure

```
Dhun/
├── index.html
├── search.html
├── playlist.html
├── artist.html
├── profile.html
├── css/
│   └── style.css
├── images/
└── screenshots/
```

## Current state

The desktop UI for all 5 pages is done. It is a front-end practice project, so buttons do not actually play music yet.

Things I still want to add later:

- Responsive layout for smaller screens
- Dark mode
- Actual song playback, probably after I learn JavaScript


