# Agent log

Add a dated entry each time you work with your AI coding agent, with the newest entry at the bottom. Each entry records what you asked the agent, what it produced, and what you checked or changed. Paste your key prompts in exactly as you typed them. Include at least one time the agent got something wrong, and how you caught it.

Copy this outline for each entry:

```markdown
## YYYY-MM-DD: What you worked on

- **Asked:** "Paste your prompt here."
- **Agent produced:** What it made or changed.
- **Checked or changed:** How you checked it, and what you fixed.
```

## 2026-12-14: Add light and dark report themes

- **Asked:** "Read AGENTS.md first. My report page is already on main. Add a light and dark mode toggle at the top of the page. Make sure the charts stay readable in both modes. When you are done, commit the changes and open a pull request into main."
- **Agent produced:** Added an accessible, persistent theme toggle, dark-mode color tokens, and responsive masthead styling.
- **Checked or changed:** Tested the page in both themes at a 375px viewport; all chart bars rendered without horizontal overflow, and the saved theme restored after reload. Chart label contrast was 12.93:1 in light mode and 15.95:1 in dark mode. The initial light-mode gold bar contrast was 2.94:1 against its track; caught by measuring contrast and corrected to 3.37:1.

## 2026-12-14: Add a responsive sales explorer

- **Asked:** "Now, keep all 10 questions the same (keep the same answers, charts, and data), but incorporate these features into the website if they are not already incorporated: Filters and key numbers: Filters for campus area or city, year, number of bedrooms, and price range. Key numbers, such as the median sale price and the number of sales, are shown and update automatically when the filters change. Map filter: An interactive map that shows the campus or city locations. Selecting a location filters the related charts and numbers to that area. The dataset does not include campus coordinates. Your agent can look up the campus landmarks listed in the data description sheetLinks to an external site., or place each city at the median latitude and longitude of its sales. Range filter with a slider and number inputs: A range filter for at least one of living area, distance from campus, or year built, with both a draggable range slider and number inputs for the minimum and maximum, so a visitor can set the range roughly by dragging or exactly by typing. The slider and the inputs stay in sync. A range filter for price is welcome but does not count for this item. Home feature filter: Filter by garage, basement, or fireplace. Treat blanks as unknown, not as "no": offer Any, Yes, No, and Unknown as choices. Shareable filters: The current filter settings are saved in the page address, so opening a copied link shows the same view. Side-by-side comparison: Select two campus areas or cities and compare at least their median sale price and number of sales side by side. Sortable table: A results table that sorts when a column header is clicked. Responsive layout: The layout, charts, and controls adapt to desktop, tablet, and phone screens. On a phone, nothing should need sideways scrolling. Light and dark modes: A toggle switches between light and dark modes. Charts, the map, and controls stay readable in both. Data and methods section: A section that states the rules you used (the price rule, how days on market is computed, and how missing values are handled) and cites the dataset. This item also checks that Q1 to Q10 use at least three different chart types."
- **Agent produced:** Added a separate interactive explorer above Q1–Q10 with campus/city/year/bedroom/price filters, median-price and sale-count KPIs, an interactive city-location map using median sale coordinates, linked living-area sliders and number inputs, home-feature unknown handling, shareable URLs, city/campus comparisons, and a sortable results table. Added data-and-methods notes and responsive layouts, including compact mobile SVG charts; the original ten question answers and calculations remain unchanged.
- **Checked or changed:** Ran `node --check` on the embedded JavaScript and `git diff --check`. Tested at 320px, 375px, and 768px widths with no horizontal overflow; verified map selection, unknown basement filtering, slider/input synchronization, sortable results, URL restoration for explorer and Q7–Q10 controls, dark-mode rendering, 18 map markers, and all ten question sections. Browser console reported no errors.

## 2026-12-14: Add Insights reflection

- **Asked:** "Add a separate section near the end called "Insights" addressing these two questions. P1. Data quality (5 points). Pick one data-quality problem from the "Five things that will bite youLinks to an external site." section of the data description sheet (docs/data_description_sheet.mdLinks to an external site.). Explain how you handled the problem and how it changed your analysis results, if it did. Show the effect with numbers, for example a median, a mean, or a ranking before and after your rule, and include at least one chart or table.
P2. Working with a coding agent (5 points). Discuss how using a coding agent to perform the analysis was different from performing the analysis yourself with pandas or SQL in a Jupyter notebook, and which method you prefer. Use specific examples from this project, such as a step that went faster, a mistake the agent made and how you caught it, or something that would have been harder in a notebook."
- **Agent produced:** Added an Insights section with a before-and-after table applying the existing $10,000–$5,000,000 sale-price rule, plus a project-specific comparison of coding-agent and notebook workflows.
- **Checked or changed:** Calculated the table values from the CSV: the rule retains 35,371 of 35,442 sales; the median remains $410,000 and the mean changes from $509,380 to $500,972. Used the documented theme-contrast correction as the coding-agent example.
