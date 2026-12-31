# G54 Labs

Where every job starts.

This is the portfolio site of Mike Watkins, a software engineer turned manufacturing engineer in San Diego. It includes:

- A G-code simulator that cuts a 6061-T6 aluminum plate in 3D and raises alarms for common programming mistakes
- A feeds and speeds lookup for end mills, drills and face mills (`feeds-speeds.html`)
- CNC Runtime Analysis, which turns machine run logs into cycle times and a schedule (`cnc-runtime.html`)
- GD&T inspection tools for holes, surfaces and bench setups (`gdt-tools.html`)
- A two-page GD&T quick reference card (PDF)
- An autonomous drone project, with real code for the parts that work in simulation
- ATLAS, a voice assistant for Windows, with screenshots and code samples
- Projects, experience and certifications

The site is four HTML pages with no build step. The only JavaScript library is `xlsx.bundle.js` (xlsx-js-style, Apache 2.0), which loads when someone exports to Excel. Open `index.html` in a browser to run it. The pages are dark charcoal with blue and gold accents, and an open project uses the same colors. The 3D view needs WebGL and falls back to a top view without it.
