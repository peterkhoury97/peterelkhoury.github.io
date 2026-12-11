# Portfolio task plan

## Goal
Create a simple HTML/CSS/JavaScript portfolio for Peter El-Khoury, grounded in his CV and six owned projects, with genuine project screenshots and GitHub Pages deployment support.

## Phases
1. Source discovery and project identification: complete.
2. Design proposal: complete; user approved project-first direction with "proceed".
3. Written design and self-review: complete; user approved with "proceed".
4. Implementation planning: complete; writing-plans skill not installed in available skill locations. Used docs/implementation-plan.md and this existing plan to organize the approved implementation.
5. Screenshot collection and site implementation: complete.
6. Responsive, accessibility, content, and deployment checks: complete for the local site.
7. Deploy to the selected peterkhoury97/peterelkhoury.github.io repository: complete.
8. Create Europe, Gulf and Canada PDF CV editions with project and profile links: complete.
9. Render and verify all six pages and document links: complete.
10. Add Peter Personal Trainer to the portfolio and all three CV editions: complete; real public screenshot, seven CV projects, two pages each.
11. Publish and verify the trainer addition on GitHub Pages: complete; deployment run 37759286668 succeeded and all 11 public assets matched the local files.
12. Improve professional positioning, achievement highlights, recruiter access and personal narrative: complete; user approved the recommendation with "proceed".
13. Add source-backed Pektrix, FreshOps and Personal Trainer case studies: complete.
14. Check responsive layouts, links, downloads and publish the branding update: complete; Pages run 37953037601 succeeded and all 19 live files matched the reviewed local files.
15. Add English/Arabic selection and complete Arabic translations for all four pages: complete.
16. Verify RTL layouts, language persistence, accessibility, links and no-JS language choice: complete; eight pages at six widths, 68 internal links and mixed Arabic/Latin ordering passed.
17. Publish and verify the bilingual portfolio: complete; Pages run 38146480398 succeeded, all 24 public files matched and live language selection/persistence checks passed.
18. Add nicoexplorer with its genuine screenshot and source-backed project description: complete; included in all three languages and labelled as a local preview.
19. Add full French pages and accessible flag-based English/Arabic/French selection: complete; four French pages, SVG flags and shared remembered selection.
20. Verify all three languages and publish the update: complete; 12 pages at six widths and 98 local links passed. Pages run 38250059939 succeeded; all 32 public files match and live three-language navigation passed.
21. Connect private visitor analytics: awaiting the user's provider choice and site tracking configuration; no collection enabled yet.
22. Verify each project architecture against its source and describe the components and data flow: complete.
23. Publish architecture summaries in English, Arabic and French: complete; GitHub Pages run 42232136719 succeeded, all 32 public files matched and live locale checks passed.
24. Refresh the theme and replace the hero collage with an illustrative, accessible banking workflow: complete.
25. Verify the design and motion in all languages, then publish to GitHub Pages: complete; Pages run 42518567932 succeeded, live motion checks passed and all 32 files matched.
26. Add compact project workflow animations that reuse the banking diagram behavior: complete.
27. Verify the sequences in all three languages and publish: complete; Pages run 42519581858 succeeded, live playback checks passed and all 32 public files matched.
28. Present client services, project proof and a project inquiry path on the homepage: complete.
29. Check the client journey and publish the branding update in English, Arabic and French: complete. Pages run 48791098567 succeeded, the live inquiry path passed, and all 32 published files matched.

## Next Step
The client-facing branding update is live and verified. Visitor analytics setup remains pending.

## Decisions
- Plain HTML, CSS, JavaScript; no framework or build step.
- Six project stories: Pektrix, FreshOps, trading scanners, LeadBot, Sports Booking, Peter Personal Trainer.
- User chose both TradingView and P2P scanners under one trading project.
- Current workspace was empty and had no Git repository at discovery.
- Keep the established visual design; clarify senior Java/.NET positioning and connect each achievement to its employer.
- Publish the existing regional CV editions as additional downloads. Preserve the original CV download.
- LinkedIn, availability, relocation details, portrait and testimonials require real information; do not invent them or add placeholders.
- Bilingual pages stay plain static HTML. Separate Arabic URLs support no-JS choice; a small shared script remembers the preference when storage is available.
- Arabic uses RTL document direction; screenshots, technology names, URLs and original English PDFs retain their correct orientation.

## Errors Encountered
| Error | Resolution |
|---|---|
| RTK cannot execute PowerShell built-in Get-ChildItem directly | Use rtk proxy powershell -NoProfile -Command. |
| Listing C:/Users/peter was denied | Use exact project paths returned by Codex project inventory. |
| CV extraction hit Windows output encoding error | Use Python -X utf8. |
| Broad file search returned excessive vendor assets | Limit later searches to relevant extensions and subdirectories. |
| Shell sandbox setup refresh fails | Use approved elevated shell calls; file editing tools still work. |
| Browser UI automation sandbox startup fails | Use bundled headless Playwright for local screenshot/website checks. |
| TradingView screenshot connector unavailable | Use actual P2P dashboard image for combined card; describe TradingView separately. |
| Jinja2 unavailable in bundled Python | Render the two original frontend template loops with standard-library substitutions. |
| Tablet overflow caused by fixed screenshot heights | Set global image height:auto; all five responsive widths pass. |
| Live hash verification ran while the Pages deployment was still in progress | Wait for the deploy step to complete before verifying newly published files. |
| Patch rejected delete/add operations for the same file | Split removal and addition into sequential patches. |
| Local preview stopped between sessions | Restart the existing static server in a hidden process before browser checks. |
| Selecting the already active language left the chooser open on same-page navigation | Close the chooser on any language-link click, including the current language. |
