# IS 3060 Final Project: One Connected Rental System for WOC

**Salient Solutions** · KPMG Consulting Project · IS 3060-010, Fall 2026, University of Utah

**Team:** Johan Botero, Sam Price, Connor Kinworthy, Gavin O'Connell  
**Project track:** Track A: Digital Transformation  
**Client:** Wasatch Outfitters Collective (WOC), an outdoor retailer with stores in Downtown SLC, Sandy and Park City

## Problem statement

WOC runs rentals and repairs at each store in a separate spreadsheet, with repairs on paper tags. No store can see an item's real status. In 500 rentals from January to June 2026:
- 86 rentals (17.2%) came back damaged
- 48 (9.6%) came back late
- 20 (4.0%) went out while the item was already damaged
- 33 rentals were double-booked, 23 of them at Sandy, the store with the fewest rentals

**Our recommendation:** replace the three spreadsheets with one shared rental and repair record. Every check-out goes through a status check, so booked or damaged gear can't go out. Roll it out in stages over 6–12 months, starting with a 30-day pilot at Sandy.

## Final presentation

[Salient Solutions – WOC Digital Transformation (slide deck)](https://claude.ai/artifact/TgQAG8vdJ9diy7LMfqkVjR): 13 slides, about 10 minutes, presented live in class. PDF copy: [Presentation/Salient-Solutions-WOC-Final-Presentation.pdf](Presentation/Salient-Solutions-WOC-Final-Presentation.pdf).

## Repository contents

The six Track A milestones come from the course's Track A page. The professor's Dec 1 announcement also requires Labs 8 and 10. Lab 9 is the source for the presentation's risk slide.

| Milestone | Folder | Lab | Artifacts | How it supports the recommendation |
| --- | --- | --- | --- | --- |
| 1. Business intelligence & problem definition | [Lab02-Tableau](Lab02-Tableau) | Lab 2: Tableau BI Data Visualization | `WOC_Dashboard_Screenshot.png` (the dashboard), `WOC_Dashboard.twb` (workbook: rentals by location, double-bookings by location and category, rentals by month), `woc_track_a_rentals.csv` (source data), `Global_Superstore.twb` (Part 1 practice), write-up of the insights | Shows that Sandy has the most damaged returns and 70% of double-bookings, and that road bikes have the highest damage rate (24.5%) |
| 2. Digital process & solution design | [Lab06-Process-Redesign-Gemini](Lab06-Process-Redesign-Gemini) | Lab 6: IS Collaboration with Google Drive & Gemini AI | Team report designing an AI-supported information system, with a supplier-to-customer workflow diagram and a business process diagram (built for an import-business client) | The same workflow-mapping method is applied to WOC's check-out process on slide 4 of the deck |
| 3. User experience prototype | [Lab03-Thunkable](Lab03-Thunkable) | Lab 3: Mobile App Using Thunkable | `Lab3-Thunkable-App-Screens.png` (both app screens: item ID entry, then equipment status) and a reflection on the rental status app | The status check staff run at the counter before any item goes out |
| 4. Cloud infrastructure evaluation | [Lab05-Cloud-VM](Lab05-Cloud-VM) | Lab 5: Creating a Virtual Machine in Google Cloud | Screenshot of the running Compute Engine VM instances; business reflection on cost, scaling and single points of failure | Basis for the platform evaluation (slide 6): host the shared record in the cloud instead of on store computers |
| 5. AI-assisted process prototype (vibe-coded) | [Lab07-WebPage](Lab07-WebPage) | Lab 7: Building a Web Page with ChatGPT | `index_v1.html` → `index_v2.html` → `index_v3.html` (three iterations), `prompt-log.md` (the ChatGPT prompts for each version), write-up | Pattern for the managers' queue: one place for every item, overdue flags, CSV export |
| AI / CRM opportunity | [Lab08-AI-Social-Media-Assistant](Lab08-AI-Social-Media-Assistant) | Lab 8: AI Social Media Assistant | Information system design for an AI assistant, with a human approval gate and a feedback loop | Drafts consistent replies to WOC customers across phone, email and Instagram, with staff approval |
| Cybersecurity & governance | [Lab09-Cyber-Risk](Lab09-Cyber-Risk) | Lab 9: Cybersecurity Crisis Investigation | Evidence register, incident timeline, AI verification log and board decision memo | Basis for the deck's three risks and controls (access offboarding, data exposure, AI errors) |
| AI strategy & implementation | [Lab10-AI-Strategy-Outsourcing](Lab10-AI-Strategy-Outsourcing) | Lab 10: AI Strategy and Outsourcing Decision | Teachable Machine proof of concept (5 of 7 test photos correct), hybrid sourcing recommendation, 90-day pilot plan and KPIs | AI photo intake pilot, plus the phased roadmap and success measures |
| Final presentation | [Presentation](Presentation) | Executive consulting presentation | `Salient-Solutions-WOC-Final-Presentation.pdf` (13 slides) | The recommendation, built from the labs above |

## Project timeline

Each lab was completed and submitted on Canvas during the semester. The files were added to this repository in December.

| Date submitted | Work |
| --- | --- |
| Sep 4, 2026 | Group project proposal: Track A chosen |
| Sep 13, 2026 | Lab 2: Tableau dashboard of WOC rental data |
| Sep 22, 2026 | Lab 3: Thunkable mobile prototype |
| Oct 4, 2026 | Lab 5: Google Cloud VM evaluation |
| Oct 22, 2026 | Lab 6: Process and system design with Gemini |
| Oct 29, 2026 | Lab 7: Vibe-coded web prototype (3 iterations) |
| Nov 8, 2026 | Lab 8: AI assistant design |
| Nov 12, 2026 | Lab 9: Cybersecurity investigation |
| Nov 22, 2026 | Lab 10: AI proof of concept and sourcing decision |
| Dec 2026 | Final presentation |

## How to open the files

- **Tableau dashboard:** open `Lab02-Tableau/WOC_Dashboard.twb` in Tableau Desktop. If Tableau can't find the data, point it to `woc_track_a_rentals.csv` in the same folder. The screenshot shows the dashboard without Tableau.

## How to view the prototype

Download any of the three `index_v*.html` files from `Lab07-WebPage` and open it in a web browser; no install is needed. In `index_v3.html`, the Status and Sort by menus filter the queue and the summary cards, and **Download CSV** exports the current view.
