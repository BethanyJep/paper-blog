# my blog

> bethanyjep blog powered by Hugo and PaperMod theme

Welcome to my small garden on the internet. I am in Developer Relations. I love teaching, building, creating and making my little corner of the world better everyday.

## What you will find here

- **Tech**: AI, GitHub, Azure, and developer experiences
- **Personal**: my random reflections on life, productivity, and experiences.
- **Events**: Meetups, conferences, and community events

all my musings are here. 

## find me on the interwebs

- **Website**: [bethany-jep.com](https://bethany-jep.com/)
- **Newsletter**: [The ABCD of AI](https://abcdofai.substack.com/)
- **LinkedIn**: [@bethany-jep](https://www.linkedin.com/in/bethany-jep/)
- **Twitter**: [@bethanyjep](https://twitter.com/bethanyjep)
- **GitHub**: [@bethanyjep](https://github.com/bethanyjep)
- **Linktree**: [linktr.ee/bethanyjep](https://linktr.ee/bethanyjep)
- **YouTube**: [@bethanyjep](https://www.youtube.com/@bethany-jep)

## Built With

- **[Hugo](https://gohugo.io/)** 
- **[PaperMod](https://github.com/adityatelange/hugo-PaperMod)** 
- **Hosted on**: GitHub Pages and [GoDaddy](https://sso.godaddy.com/) 

## Adopt the site

### Prerequisites
- [Node.js and npm](https://nodejs.org/)
- Python 3 (for the test suite)

### Local development

1. Clone the repository:
```git clone https://github.com/bethanyjep/paper-blog.git ```
2. Navigate to the folder:
```cd paper-blog```
3. Install the project-local Hugo binary and dependencies:
```npm ci```
4. Start the development server:
```npm run serve```
5. Build for production:
```npm run build```

### Project Structure
```
├── content/
│   ├── posts/          # Blog posts
│   ├── archives.md     # Archives page
│   └── search.md       # Search page
├── themes/PaperMod/    # Theme files
├── public/             # Generated site
└── hugo.yaml           # Site configuration
```

## Writing

Posts are written in Markdown and stored in `content/posts/`. Each post includes frontmatter with:
- `title` - Post title
- `date` - Publication date
- `tags` - Categories for the post
- `draft` - Set to `false` to publish

## Personal design

The site uses an analogue photo-journal identity inspired by instant photography,
nature, play, and teaching. Project-owned templates in `layouts/` override
PaperMod without modifying the theme submodule.

- `assets/css/extended/portfolio-personality.css`: shared colors, typography,
  responsive layouts, and dark-theme tokens.
- `layouts/partials/doodle.html`: original SVG graphics.
- `layouts/partials/moment-image.html`: responsive WebP photos, processed by Hugo.
  Existing `static/assets/images` files are also mounted as `assets/moments`.
- `layouts/index.html`: homepage stories and the interactive photo selection.
- `assets/js/personality.js`: user-controlled photo development and animation
  pause/play. Reduced-motion preferences are respected; content works without JS.
- `static/fonts/`: self-hosted fonts; Caprasimo's license is included alongside it.

Keep new stories and photographs factual. The photo button is a visual interaction,
not an audio recording or a simulated camera permission flow.

### Validation

Run `npm test`. The checks use the project-local Hugo binary to build minified
production output into a temporary directory and verify navigation, local homepage
links and images, About copy, Content dates, and series URLs. No additional Python
packages are needed.

## License

The content of this blog is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). 

You are free to:
- **Share** — copy and redistribute the material
- **Adapt** — remix, transform, and build upon the material

As long as you provide appropriate attribution.

The code/technical implementations are licensed under the [MIT License](LICENSE).

*"Life is a huge heap of laundry. It doesn't stop. It doesn't even pause. It keeps piling up."* 🧺