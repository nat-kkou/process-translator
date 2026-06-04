# Analogies: AI/Engineering Actions → Workplace Workflow

A starter library of analogies for translating technical actions into language that maps onto workflows non-engineering users already know.

This file is meant to grow. As the user's specific role context develops, extend the relevant sections with analogies drawn from their actual day-to-day work.

**Important**: an analog is a bridge, not a definition. Use it to get the user to a recognizable mental shape, then let them refine the picture themselves through repeated exposure. Be willing to say when no analog fits.

---

## File operations

- **Create file** ≈ Filing a new document into a folder
- **Edit file (in place)** ≈ Marking up a printed document with corrections — the original is changed, not duplicated
- **Delete file** ≈ Shredding a document — though digital deletion is often more recoverable than physical
- **Move / rename file** ≈ Re-filing a document into a different folder, or relabeling the folder it's in
- **Copy file** ≈ Photocopying a document for a different department to use independently
- **Read file** ≈ Pulling a document out of the cabinet to look at it (the document itself isn't changed)

## Data operations

- **Merge two datasets** ≈ Cross-referencing two printed lists by a shared identifier (the move VLOOKUP makes in Excel, or hand-matching forms by ID number)
- **Filter rows** ≈ Pulling only certain forms out of a stack based on a rule
- **Sort data** ≈ Putting forms in alphabetical, date, or numerical order
- **Transform / clean data** ≈ Standardizing how names, dates, or addresses are written across a stack of forms so they can be cross-referenced
- **Group / aggregate** ≈ Counting how many of each category there are, or summarizing a stack of forms into a single tally sheet
- **Deduplicate** ≈ Going through a stack and removing the second copy whenever you find a repeat

## Code execution

- **Run script** ≈ Following a written procedure step-by-step without deviation. Whatever the procedure says to do, gets done in order
- **Function** ≈ A standard procedure with named inputs and outputs (like a form template — you fill in the blanks, the procedure runs, you get a defined result)
- **Loop** ≈ Doing the same thing to every item in a list — one at a time, in order
- **Conditional logic** ≈ "If this, then that" branching instructions
- **Variable** ≈ A label on a sticky note. The label stays the same; what's written on the note can change. References to the label always pick up the current contents

## Network / external services

- **API call** ≈ Asking another department for specific information by sending a formally-structured request and waiting for a formally-structured reply
- **HTTP request** ≈ Mailing a letter to a specific address and waiting for a reply to come back
- **Authentication** ≈ Showing your ID badge before being let into a system or department
- **Webhook** ≈ A standing arrangement that another office will notify you immediately when a certain event happens, so you don't have to keep checking
- **Rate limit** ≈ A receptionist who only takes a certain number of requests per hour — over that, you have to wait

## Environment / setup

- **Install package / dependency** ≈ Adding a specialized tool to your workshop before you can use it for a specific job
- **Update package** ≈ Replacing an old version of that tool with a newer one (sometimes the new tool works slightly differently — that's why updates can break things)
- **Virtual environment** ≈ Setting up a completely separate workstation with its own tool set, so what you do here doesn't affect your main workspace
- **Environment variable** ≈ A label kept in your workspace that other procedures can read — often used for things like settings, identities, or credentials

## Version control / deployment

- **Commit** ≈ Signing the work log to say "this is the state of things as of now, with this label". A bookmark you can come back to
- **Push** ≈ Sending the updated documents to the central office so they have the same version you have
- **Pull** ≈ Picking up the latest version from the central office so your local copy matches
- **Branch** ≈ Making a parallel copy of all the documents to try changes in, without touching the main version
- **Merge (branches)** ≈ Combining changes from the parallel copy back into the main version
- **Deploy** ≈ Publishing the updated version so end users can actually see and use it
- **Rollback** ≈ Pulling the new version off the shelf and putting last week's version back in its place
- **Build** ≈ Assembling the final ready-to-use version from all the parts (like binding loose pages into a finished report)

## Background / async

- **Run in background** ≈ Starting a slow task and walking away to do other work while it runs. You'll come back to check the result later
- **Schedule task** ≈ Putting a recurring event on the calendar so it runs automatically at the set time
- **Queue** ≈ A waiting line — items get processed in order as workers become available

---

## Things without a clean analog (be honest)

Some technical actions don't map cleanly to a pre-AI workflow. When you can't find a good bridge, say so directly. A forced analog is worse than no analog — it teaches the user the wrong shape.

- **Embedding / vector search** — there isn't really a manual equivalent. The closest you can say is "the AI is comparing meanings, not just words". Acknowledge that this is something AI does that no one was doing by hand before
- **Hash / checksum** — the "fingerprint of a document" analog is loose enough to mislead. If you need to explain, say it's a way of checking that two files are identical without comparing them line by line
- **Recursion** — almost always better explained directly than analogized. "A procedure that calls itself, getting closer to a base case each time"
- **Async / concurrent execution** — explainable but the analog ("doing multiple things at once") is misleading because async is more like "starting things and coming back when each is ready" than literally parallel
- **Pointer / reference vs value** — usually not worth explaining unless the user has hit a bug because of it. If you must, "a label that points to a thing, versus the thing itself"

For these, just be straightforward: "This one doesn't have a clean equivalent in your usual workflow. Here's what it's doing for your task right now: [direct explanation, no forced analog]."
