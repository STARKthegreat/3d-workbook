
# Tricks That Make Apps Feel Fast

20 practical techniques to make any app feel instant.  
Source: [@Voxyz_ai](https://x.com/Voxyz_ai/status/2138356949754286327)  
Pro tip from the post: drop the original pictures into Claude Code / Codex and let it pick which ones your app needs.

---

## 1. Don’t Wait for the Server
**Ask your AI for:** optimistic UI  
Change the screen first. Save in the background.

### How to build it
- Show it at once (the like, the message, the new name).
- Tell the server afterwards. The user never sees this part.
- Undo it if saving fails. Say so in one short line.

**Paste into your AI**  
Find the buttons that make people wait for the server. Change the screen first, save in the background, and undo only that change if it fails. Not for payments, bookings or one-way actions.

- Seen in: WhatsApp  
- Common mistake: Doing this with payments  
- Test: Tap it on a slow connection. It changes at once.

---

## 2. The Head Start
**Ask your AI for:** upload on select  
Start the slow part while they’re still typing.

### How to build it
- Find the slow step (uploading, resizing, checking a price).
- Start it one screen earlier.
- Throw it away if they cancel.

**Paste into your AI**  
Start uploading a file as soon as the user picks it, while they fill in the form. On save, attach it, or wait for it to finish. Keep it private until then, and delete files that never get saved.

- Seen in: Instagram (2011)  
- Common mistake: Starting the upload when they tap Share  
- Test: Pick a big file, type for a minute, save. No waiting.

---

## 3. Undo, Don’t Ask
**Ask your AI for:** undo toast  
Do it now and offer a way back.

### How to build it
- Do it right away. No confirmation box.
- Offer Undo for 5 seconds.
- Don’t erase it yet — only hide and mark it deleted.

**Paste into your AI**  
Replace "Are you sure?" on delete and archive. Do it at once and show Undo for 5 seconds. Hide deleted items, and erase only those 30 days later. Still ask if it can't be undone.

- Seen in: Gmail  
- Common mistake: Undo that loses the attachments  
- Test: Delete something with a file in it, then undo. All back?

---

## 4. The Skeleton Screen
**Ask your AI for:** skeleton screen  
Draw the shape of the page first, then fill it in.

### How to build it
- Copy the real layout (same boxes, same sizes, still empty).
- Show it right away.
- Fill it in piece by piece.

**Paste into your AI**  
Replace full page spinners with a skeleton that matches the real layout box for box. Show each part as soon as its own data arrives.

- Seen in: Facebook  
- Common mistake: Boxes that don’t match the page  
- Test: Open it on a slow connection. Grey boxes, not a spinner.

---

## 5. Yesterday’s Screen First
**Ask your AI for:** stale-while-revalidate  
Open with what they saw last time. Refresh it quietly.

### How to build it
- Save the last screen (on the phone or in the browser).
- Show it the second they open. No spinner.
- Add new things quietly. Don’t move what they’re reading.

**Paste into your AI**  
Save the last data of the main screens on the device, per user. Leave out passwords and payments. On open, show it at once, refresh it without moving the page, and wipe it on log out.

- Seen in: Slack  
- Common mistake: Showing an old price as if it were new  
- Test: Reopen it on a slow connection. The list is already up.

---

## 6. Load on Hover
**Ask your AI for:** prefetch on hover  
The mouse gets there before the click. Use that time.

### How to build it
- Watch for the hover (on phone: first touch).
- Load that one page only.
- Keep it ready for a few seconds, then let it go.

**Paste into your AI**  
Preload a page when the mouse rests on its link for 100 ms, or when a finger touches it. Never preload links that change something, like log out or delete.

- Seen in: McMaster-Carr  
- Common mistake: Preloading every link at once  
- Test: Click one link fast. Rest on another first. Compare.

---

## 7. The 0.1-Second Button
**Ask your AI for:** pressed state  
Every tap gets an answer right away.

### How to build it
- React when the finger lands (color, size or shadow).
- Stay under 0.1 seconds.
- Say you’re busy after 1 second (spinner in the button).

**Paste into your AI**  
Give every button a pressed state within 100 ms. Buttons that save or send should ignore a second tap until the first is done, show progress after 1 second, and work again if it fails.

- Seen in: Duolingo  
- Common mistake: A button that looks the same after the tap  
- Test: Press and hold. It should change before you let go.

---

## 8. Stream It
**Ask your AI for:** stream the response  
Show the first words while the rest is being written.

### How to build it
- Send it in pieces.
- Get the first words out fast.
- Add a stop button.

**Paste into your AI**  
Stream AI answers as they're being written. Show that it has started within a second, keep the scroll steady, and add a stop button that also stops it on the server.

- Seen in: ChatGPT  
- Common mistake: A 12-second spinner, then a wall of text  
- Test: Ask for something long. It starts within 2 seconds.

---

## 9. Show the Work
**Ask your AI for:** step-by-step progress  
A wait feels shorter when they can see what it’s for.

### How to build it
- Name the real steps.
- Tick them off as they happen.
- Show early results.

**Paste into your AI**  
For anything slower than 3 seconds, replace the spinner with the real steps, ticked off as they happen. Show partial results as soon as there are any. Never invent a step.

- Seen in: Kayak  
- Common mistake: Fake steps that always take 4 seconds  
- Test: Turn off the internet halfway. The ticks stop too.

---

## 10. The Next One Is Ready
**Ask your AI for:** prefetch the next items  
Load the next photo or video while they’re on this one.

### How to build it
- Stay 2 or 3 ahead.
- Slow connection? Only 1.
- Clear the old ones.

**Paste into your AI**  
While the user looks at one item, load the start of the next 3 in the background. Load only 1 if the last was slow, and drop items more than 5 back.

- Seen in: TikTok  
- Common mistake: Loading more only at the bottom of the list  
- Test: Stay for five seconds, then swipe twice. No spinner.

---

## 11. Blurry First, Sharp Later
**Ask your AI for:** blur-up placeholder  
Show a tiny blurry photo, then swap in the real one.

### How to build it
- Make a tiny copy.
- Put it inside the page.
- Fade in the real photo (200 ms).

**Paste into your AI**  
For photos on the first screen, make a tiny blurred copy and put it straight into the page. Fade in the full photo over 200 ms. Do it for new uploads and for the photos already there.

- Seen in: Wolt (BlurHash)  
- Common mistake: An empty white box while the photo loads  
- Test: Open it on a slow connection. No empty white boxes.

---

## 12. Answer While They Type
**Ask your AI for:** debounced live search  
Start searching before they press Enter.

### How to build it
- Search as they type.
- Wait for a tiny pause (150 ms).
- Keep the old results up until the new ones arrive.

**Paste into your AI**  
Make search run while the user types, 150 ms after the last key. Keep the old results up until the new ones arrive, and ignore late answers to an older search.

- Seen in: Google  
- Common mistake: Clearing the list on every key  
- Test: Type three letters and wait. Results, without Enter.

---

## 13. Keep the Old Page Up
**Ask your AI for:** pending navigation  
Keep the old page until the new one is ready.

### How to build it
- Leave the old page alone.
- Show a thin bar on top after 300 ms.
- Swap everything at once.

**Paste into your AI**  
For pages that load in about a second, keep the current one on screen until the next is ready. Show a thin bar on top after 300 ms, and say so if the page fails to load.

- Seen in: GitHub  
- Common mistake: A white flash on every page change  
- Test: Click through five pages. You should count zero flashes.

---

## 14. Only Draw What They See
**Ask your AI for:** list virtualization  
A list of 10,000 should scroll like a list of 10.

### How to build it
- Draw the rows on screen + a few above and below.
- Remember the scroll position.
- Keep search working on rows that aren’t drawn yet.

**Paste into your AI**  
Find lists that can grow past 100 rows. Draw only the rows on screen plus a few above and below. Keep the scroll position when the user comes back, and make the app's search cover every row.

- Seen in: X  
- Common mistake: Drawing all 10,000 rows at once  
- Test: In a test copy, add 5,000 rows, then scroll.

---

## 15. Load What They See First
**Ask your AI for:** lazy loading  
Load the product before the reviews.

### How to build it
- Top of the page first (title, price, main picture).
- The rest when they scroll.
- Hidden things last.

**Paste into your AI**  
List everything that loads before the first screen is usable. Keep what's visible and what its buttons need, and load the rest when it's needed. Show me the before and after.

- Seen in: YouTube  
- Common mistake: Waiting for a chat bubble nobody opens  
- Test: Open it on a slow connection. The top is ready first.

---

## 16. Say How Much Is Left
**Ask your AI for:** time remaining  
People can wait when they can see the end.

### How to build it
- Give a number (“10 seconds” or “14 of 20”).
- Show it moving.
- Round the time up.

**Paste into your AI**  
For waits longer than 10 seconds, show how much time is left and what's happening now. Work it out from real progress and round it up. If you can't tell, show the step you're on.

- Seen in: Uber  
- Common mistake: A number that jumps from 2 minutes to 7  
- Test: Time one real run. Did it finish by then?

---

## 17. Let Them Keep Working
**Ask your AI for:** background task panel  
Don’t lock the screen. Let it run in the corner.

### How to build it
- Move it to a corner.
- Leave everything else open.
- Tell them when it’s done (with a link).

**Paste into your AI**  
Run uploads, exports and long jobs in the background so they survive a page change. Show them in a small box in the corner, offer a retry if one fails, and warn before closing the tab.

- Seen in: Google Drive  
- Common mistake: A spinner over the whole screen  
- Test: Start an export and open another page. Is it still going?

---

## 18. Nothing Jumps
**Ask your AI for:** prevent layout shift (CLS)  
A page that moves while it loads feels broken.

### How to build it
- Give every picture a size before it loads.
- Save room for ads and banners.
- Never push things down.

**Paste into your AI**  
Reserve the space for every picture, video, ad and banner before it loads, on phone and desktop. Keep the layout shift score (CLS) under 0.1 and show me the before and after.

- Seen in: Google Search  
- Common mistake: A cookie banner that pushes the page down  
- Test: Reload on a slow connection. No button moves.

---

## 19. Two Keys, Anywhere
**Ask your AI for:** command palette  
The fastest click is the one they don’t have to make.

### How to build it
- One shortcut opens it all (Cmd+K / Ctrl+K).
- Show the key next to the action.
- Show results in 0.1 seconds.

**Paste into your AI**  
Add a Cmd+K menu (Ctrl+K on Windows) that finds every page and action this user is allowed to use. Show each shortcut beside its action, and still ask if it can't be undone.

- Seen in: Superhuman / Linear  
- Common mistake: Shortcuts that nobody can find  
- Test: Do one whole task without touching the mouse.

---

## 20. Hide the Wait
**Ask your AI for:** page transition  
A short animation covers a short wait.

### How to build it
- Move as soon as they tap.
- Load while it moves.
- Keep it short (200–300 ms).

**Paste into your AI**  
On tap, start loading and move to the new screen with a 200 to 300 ms transition. Never hold back a screen that's ready. Show a skeleton if it isn't, and respect reduced motion.

- Seen in: iPhone  
- Common mistake: A one-second animation on a fast screen  
- Test: Open a slow screen. It starts moving as you tap.

---

## How to Use This

Copy any “Paste into your AI” block and drop it into Claude Code, Cursor, Codex, or Grok while you’re in the relevant file.  
Or paste the whole file and say: “Apply the most relevant tricks to this screen.”
