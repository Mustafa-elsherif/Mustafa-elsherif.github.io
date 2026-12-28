# Mustafa Nabil Abdelraheem: portfolio

[![Opening section of the portfolio](docs/page.webp)](https://mustafa-elsherif.github.io)

**[mustafa-elsherif.github.io](https://mustafa-elsherif.github.io)**

Professional portfolio of Mustafa Nabil Abdelraheem, AI and Machine Learning Engineer. It opens with the seventeen strongest projects as short case studies, strongest first, then nine notable ones, fourteen MCP servers with their tools, services, a searchable index of the other projects, research, expertise and experience.

## Implementation

- A single static HTML file with inline styles and script. No framework, build step or tracking. The only outside requests go to the author's own demonstration servers, which sleep when idle and are woken as a visitor nears them; a content security policy enforces this.
- Every picture comes in three widths of AVIF with a WebP fallback, over a tiny blurred copy inside the page, so there is something to see at once on a slow line. The rest are fetched ahead of scrolling.
- Project footage is recorded from the live applications. It lies over its picture, appears only when it can play, and is left out where reduced motion or reduced data is requested.
- Responsive from phone to desktop, keyboard accessible, and checked with axe.

```sh
python -m http.server 8000      # http://localhost:8000
```

## Licence

Code under the [MIT licence](LICENSE). Typeface: [Instrument Sans](https://github.com/Instrument/instrument-sans), [SIL Open Font License](fonts/OFL.txt). The portrait and text may not be reused. Image sources are credited in the respective projects.
