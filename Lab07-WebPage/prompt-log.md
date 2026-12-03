# Lab 7 prompt log: vibe-coded invoice tracker

ChatGPT built the prototype through three prompts. Each prompt produced one version of the page (`index_v1.html`, `index_v2.html` and `index_v3.html`). The prompts below are copied from our Lab 7 write-up.

## Prompt 1 → index_v1.html (current process)

> You are a web development assistant. Create a simple, responsive, single-page website using HTML, CSS, Bootstrap, and only client-side JavaScript.
>
> Organization or business area: Accounting department
> Business process: Tracking invoices for approval and payment
> Process users: management and analysis
> Current process problem: It could be messy trying to link invoices and approvals if there are two different systems in place; making it all in one place helps improve the process and eliminates any double-barreled entry.
>
> The webpage should represent the current or basic version of this process. Include:
> 1. A navigation bar with Home, About, and Contact links
> 2. A hero section explaining the organization and process
> 3. An "About the Process" section explaining who uses the process and why
> 4. A "Process Updates" or "Current Information" section
> 5. A footer with contact or social media links
> 6. A responsive Bootstrap layout
>
> Use realistic content related to my chosen process. Add comments in the code to explain the main sections. Provide the complete code in one file that I can save as index_v1.html.

## Prompt 2 → index_v2.html (improved process)

> This is going to be for backend users who will already be trained on how to use the website. Make it simpler by getting rid of the descriptions of who uses it and stuff like that. Also it is kind of confusing how the invoices are organized. Make them organized by date for the default. The dropdown bar should have the same options of only seeing the ones that are pending, approved or rejected, but we should also be able to see it organized by total amount, oldest, lowest amount, and stuff like that. Don't add too many options though because it could make it too confusing. I do like the processes and current updates along with the approval limits.
>
> Using my previous webpage as the starting point, improve the business process and webpage functionality. Implement these two process improvements:
> 1. Take away information that doesn't need to be there
> 2. Improve the organized list
>
> Requirements: keep the site responsive using Bootstrap; add working client-side functionality using HTML, CSS, and JavaScript only; clearly label or comment the new features in the code; explain how each new feature improves the business process; do not remove the core information from Draft 1. Provide the complete revised code in one file that I can save as index_v2.html.

## Prompt 3 → index_v3.html (innovative process)

> We are going to do one more update on this website. There should be a download or a copy button, whichever makes more sense. This button should make it so the data in the table can be easily converted into a spreadsheet. The invoice approval and payment tracker should also change when the status and sort by is changed for the list of invoices.

## What changed

| Version | Main features | Process benefit |
| --- | --- | --- |
| v1 | Bootstrap page, invoice table with a status filter, summary cards | Invoices and approvals tracked in one place, entered once |
| v2 | Invoice list moved to the top; separate Status and Sort by menus; sorted by soonest due date; overdue flags; live total | Urgent and high-value invoices are handled first |
| v3 | Download CSV button; summary cards update with filters | No retyping into spreadsheets; figures always match the view |

## How this applies to WOC

WOC's store managers can use the same pattern with repair tickets and rentals in place of invoices. Overdue flags would mark late returns and repairs that hold up a booking.
