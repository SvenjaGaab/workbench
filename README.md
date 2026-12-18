# Workbench

Hands-on tools for change, projects and org design.

**Live:** https://svenjagaab.github.io/workbench/

Each tool is a single HTML page that runs in the browser, in English and German. Input is stored only in the viewer's own browser (localStorage). There is no server, no tracking and no request to other sites: fonts and libraries are included in this repository.

## Tools

| Tool | Folder |
| --- | --- |
| Stakeholder Map | `stakeholder-map/` |
| Roadmap | `roadmap/` |
| Timebox Timer | `timebox-timer/` |

## Sources

Stakeholder Map: based on the power-interest grid by Mendelow (1981) and Ackermann & Eden (2011). Free article on it: Ackermann, Eden & McKiernan (2024), Stakeholders in strategy making, https://strathprints.strath.ac.uk/88429/1/Ackermann-etal-JSM-2024-Stakeholders-in-strategy-making.pdf

## License

Code: MIT License, see `LICENSE`. Free to use, change and share, as long as the copyright notice stays in.

Included third-party files:

- Atkinson Hyperlegible Next and Mono fonts: SIL Open Font License 1.1, see `assets/fonts/` (copies in each tool folder)
- jsPDF 2.5.1: MIT License, see `stakeholder-map/assets/vendor/` and `roadmap/assets/vendor/`
- PptxGenJS 4.0.1 (with bundled JSZip): MIT License, see `roadmap/assets/vendor/`
- Timebox Timer gong: sound effect by Arunangshu Banerjee from Pixabay (https://pixabay.com/users/arunangshubanerjee-29054022/), used under the Pixabay Content License. The sound file is not covered by the MIT License.

By Svenja Gaab.
