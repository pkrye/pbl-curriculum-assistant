# PBL Curriculum Assistant

Spend more time studying and less time preparing to study. 

Find the AnKing cards that go with your problem-based learning (PBL) assignments. Choose a textbook chapter or workshop, preview the matching cards in your collection, and unsuspend them for study.

**[Download version 1.13.1 for Anki Desktop](https://github.com/pkrye/pbl-curriculum-assistant/releases/download/v1.13.1/PBL-Curriculum-Assistant.ankiaddon)** · [All releases](https://github.com/pkrye/pbl-curriculum-assistant/releases)

## Choose what appears on your home screen · [1.13.1](https://github.com/pkrye/pbl-curriculum-assistant/releases/tag/v1.13.1)

Click **Edit visible chapters** beside **My chapters**. Search and check individual readings, choose **Started only**, or use **Hide all** to clear the list. The edit button stays available.

To select by unit, choose a tag from your own collection, such as `PBL::Unit_2_2026`. **Only this unit** replaces your choices. **Add unit** combines units. Shared notes can match several chapters, so review the checkmarks before clicking **Save**.

Your list stays fixed for this profile until you edit it. Choose **Use the default view** to put started chapters first and automatically include future chapters again. Changing visibility leaves your cards, tags, and review history untouched.

## What’s new in 1.13.0

**[Read the full announcement](https://github.com/pkrye/pbl-curriculum-assistant/releases/tag/v1.13.0)** · You can also open **PBL → Help** and search for “release notes” offline.

- **Find today’s reviews.** Combine **Hide fully suspended** and **Due today** to see chapters you’ve started with cards due. **Has gap cards** finds readings with supplemental material. Checked chapters stay selected when hidden. Use **Show selected** to review everything before applying.
- **Build one deck per chapter.** Under **Study options → Organize selected cards into a deck**, choose **Create a new deck → Regular deck → Create separate subdecks for each chapter**. Open **Advanced deck settings** to group by textbook and choose how to handle overlaps. Regular decks change where cards live. Leave organization off to keep current decks.
- **Decide where shared cards belong.** A card can have several chapter tags and only one home deck. Keep overlaps in **Shared Cards** (the default), keep the first assignment, leave them in place, or pull them into the last matching chapter you checked. Inspect the affected cards before confirming a pull.
- **Choose gap cards separately.** Pick individual chapters or select all gaps across checked chapters, including hidden ones. Creating a regular deck preserves your gap destination unless you explicitly include selected gaps in the new deck. Check the preview for new cards and potential duplicates.
- **Review unfamiliar note types.** Skip matches you don’t recognize or include them after checking. Different AnKing versions can yield different counts. One note can generate several cards.
- **Study OPP (Experimental).** Choose the imported Demeter hybrid deck and select categories or whole sections. Subdecks count too. Check provisional LECOM lecture matches against your course.

## Install the add-on

Already installed? Choose **PBL → Check for add-on updates…** and restart Anki.

In **PBL → Choose chapters…**, expand Robbins 12 or 15 to select an individual assigned reading. **All assigned parts** selects the chapter’s assigned readings together. **All assigned gaps** includes their supplemental notes. Shared notes count once in the preview.

For a first installation, you’ll need Anki Desktop 25.02 or later and an AnKing deck already installed in your profile.

1. Download the file ending in `.ankiaddon` using the link above.
2. In Anki, open **Tools → Add-ons → Install from file** and choose the downloaded file.
3. Restart Anki. You’ll see **PBL** in the menu bar beside **File** and **Edit**.

Find **Cardiovascular Pharmacology** under **Workshops**. Under **Study options**, enter your unit number or leave it blank to skip the unit tag. The picker remembers your number for this profile and uses the current year.

## My chapters

Your Anki home screen shows the chapters you’ve chosen to study in a dark panel with left-aligned rows. Click **Unsuspend by chapter…** to open the picker. If you started a chapter before this update, select it and click **Apply** once to track it.

Each row shows how many cards are unsuspended and what percentage of those cards are new, learning or relearning, or in review. A red title means fewer than half are in review. Yellow means at least half, and green means all. Gray means you haven’t started tracking that chapter or all its cards are suspended. An **AI summary** link appears when a summary is available.

Section 4B now includes Golan 15, *Cholinergic Pharmacology*, with 61 optional gap cards.

## Study your first chapter

1. Open **PBL → Choose chapters…**, expand a textbook, and check **Unsuspend cards** beside your assigned chapter. EKG sessions are grouped under **Workshops**.
2. **Add chapter tags** is checked by default for each chapter you select. Leave it checked if you want to find those notes later in Anki’s Browser. You can also enter a personal tag such as `Exam1::Cardiology`.
3. Click **Next page**. Check how many cards will be unsuspended, how many new cards would be added, and whether any assigned notes are missing from your collection. You can go back and change your choices.
4. Already-active cards stay in their current filtered deck during ordinary chapter selection. If a requested move or suspension affects a filtered deck, review the list or use **Click here to view cards in Browse**. Return to the picker and approve the listed moves. Apply returns those cards to their home decks before moving eligible cards into any study deck you requested.
5. Click **Apply** when the preview matches what you want to study. Anki’s usual daily limits still apply.

Search by textbook, chapter, or workshop. **Show selected** narrows the list to your picks. **All chapters** selects visible readings in a textbook for unsuspension. Gap cards start unchecked for each chapter.

Use **Save selection…** to name an exam list. **Load selection…** restores its tag and gap choices and previews them against your current collection. After Apply, **Show cards in Browse** opens the exact cards from that run.

Each chapter shows its active card count and suspension status. Select its name to browse active or due cards. Choose **Suspend chapter** to suspend the whole chapter. To pause just its existing gap cards, check **Suspend gaps only** beside the chapter, then click **Next page** to review the exact count. Regular AnKing cards keep their current state. Shared cards stay active by default. You can inspect them before overriding that choice. Review the count and confirm before applying.

### Optional study tools

| If you want to… | Choose |
| --- | --- |
| Cover assigned material beyond the matched AnKing cards | **Add gap cards** beside each chapter you want to supplement. This adds new cards. Each chapter shows its available count, and the preview shows how many are actually missing. The default destination is **Paul’s Gap Cards** under your detected AnKing deck. |
| Study a chapter together while keeping cards in their home decks | **Organize selected cards into a deck → Filtered deck**. The new filtered deck appears under the AnKing parent you select. New filtered decks have **Reschedule cards based on my answers** checked so reviews update your normal schedule. A **Regular subdeck** permanently moves the selected cards to the destination you choose. |
| Find several chapters in Anki’s Browser | **Copy Search Query**. After applying the chapter tags, paste the combined search into **Browse**. |

## Protect custom tags in AnkiHub

An AnkiHub update can replace local tags. Protecting your course tags keeps chapter and exam searches working after a sync. With AnkiHub installed, choose **PBL → Copy protected tags for AnkiHub…**. Review the names and copy the list. In your AnkiHub deck’s **Manage protected data** settings, append the names to your existing protected tags and save. AnkiHub matches each name anywhere in a tag hierarchy.

## Backups and undo

Before Apply changes your collection, the assistant creates a backup and verifies it by restoring a temporary copy. If verification fails, Apply stops. To reverse a completed run immediately, choose **Edit → Undo PBL Curriculum Assistant**. For later recovery, use **File → Switch Profile → Open Backup** and select the backup shown after Apply. Restoring also rolls back reviews completed since that backup.

## New in 1.9.3

- Anki offers stable updates by default. To try early builds, check **PBL → Update preferences → Include beta updates**. Uncheck it anytime to wait for the next newer stable version. Your choice applies to startup alerts and manual checks. Existing beta users can install the stable version through **PBL → Check for add-on updates…**.
- Chapter actions also find matching cards you moved into personal decks. The assistant remembers your AnKing parent deck for each profile, even if you rename it.
- Under **Study options → Organize selected cards into a deck → Add to an existing deck**, choose a regular deck to change the cards’ home deck, or a filtered deck to add them for the current study session. Rebuilding that filtered deck uses its original saved search.

## New in 1.9.1


- **Clean up tags.** Choose **PBL → Clean up old PBL tags…** to preview the number of affected notes and filtered decks. Confirm to back up your collection and remove old IDs. Chapter, unit and personal tags stay readable. Gap notes use `PBL::Gap_Cards`. Use **Edit → Undo PBL tag cleanup** immediately afterward to reverse it. Exact old-tag references in saved searches and filtered decks will follow the notes they matched at cleanup time. Use **Copy Search Query** for a fresh chapter search that can pick up future additions.
- **Study by video.** Choose **PBL → Study by video…**, expand a tagged resource such as Boards & Beyond or Physeo, select videos, and click **Preview cards**. Shared cards count once. Confirm to unsuspend them.
- **Study options.** Find personal tags, deck destinations and optional deck creation under **Study options** in the chapter picker. New filtered decks start with rescheduling enabled.

## Updates and beta feedback

Starting with 1.6, **PBL → Check for add-on updates…** gets new installers directly from GitHub. Restart Anki after installing an update. The installer includes a chapter catalog for offline selection. The chapter picker checks GitHub for newer chapters and downloads selected supplemental gap files from Drive. Neither a GitHub account nor Drive for desktop is required.

If something looks wrong, include your Anki version, add-on version, chapter, and the exact message you saw. Keep personal collection files and backups private. [Report an issue](https://github.com/pkrye/pbl-curriculum-assistant/issues)


Open **PBL → About…** for a note from Paul and a link to his Ko-fi.

## Request a feature or study content

I’ll keep adding textbooks and chapters as I go through med school. Choose **PBL → Request a feature or study content…** to suggest a textbook, chapter, workshop, or improvement. You can also use the [anonymous student request form](https://docs.google.com/forms/d/e/1FAIpQLSf8NDcqpRHYNIzpYmZG6yX-DXaqDGac2Ubir2yR2nG4OtnoHg/viewform).
