---
section: guides
lang: en
topics: [browser-processing, privacy, repair]
slug: how-to-repair-a-corrupted-pdf
title: How to Repair a Corrupted PDF
description: "Repair a corrupted or damaged PDF in your browser, then verify the recovered pages. Learn what can be restored, what cannot, and when to stop."
h1: How to repair a corrupted PDF
lead: Rebuild the PDF, download a new copy, and check every page that matters. Repair can recover readable data, but it cannot recreate bytes that are gone.
author: Mathias
image: /articles/repair-pdf/holy-pdf-repair-ui-en-desktop.webp
published: 2026-11-30
---

To repair a corrupted PDF, keep the original untouched and open a copy in [Repair a PDF](/en/repair-pdf). Holy PDF rebuilds the file as it opens, then shows how many pages the rebuilt copy contains. Select **Repair the PDF** to get that copy, download it, and verify its page count, content, and important details before using it.

Repair is recovery, not reconstruction. If part of the original file is missing, no repair tool can infer the exact pages, text, images, or attachments that occupied those missing bytes. Getting another copy from the sender, download source, backup, or storage history is always preferable when that option exists.

<figure class="article-visual article-visual--hero">
  <picture>
    <source media="(max-width: 40rem)" srcset="/articles/repair-pdf/holy-pdf-repair-ui-en-mobile.webp" width="390" height="450" />
    <img src="/articles/repair-pdf/holy-pdf-repair-ui-en-desktop.webp" alt="English Holy PDF interface after reading three pages from a synthetic damaged PDF" width="960" height="521" loading="eager" decoding="async" />
  </picture>
  <figcaption>The current interface shows the three pages exposed by the rebuilt copy of a synthetic test document.</figcaption>
</figure>

## First, diagnose the damaged PDF

Use this decision tree before changing anything:

1. **Can you get another copy?** Download it again, ask the sender to resend it, or restore a previous version. Compare its file size with the damaged copy if you can. A complete source is safer than a repair.
2. **Does the PDF open and show every expected page?** Keep the original. Repair may still rewrite a healthy PDF, but it will not tell you whether anything was actually broken.
3. **Does it fail to open, stop after some pages, or report a damaged file?** Try [Repair a PDF](/en/repair-pdf) on a duplicate of the file.
4. **Is it password-protected?** Continue only if you know the password. The rebuilt copy keeps the same password protection.
5. **Does it already contain a digital signature?** Do not repair it. Rewriting a signed PDF would invalidate the signature, so Holy PDF refuses the file.
6. **Does the repair tool report that nothing can be read?** Stop processing that copy and look for another source. Repeated rewrites cannot restore data that is absent or unreadable.

A PDF can be corrupted even when its pages are still present. For example, an interrupted download may leave the file without a complete ending, or its cross-reference data—the map a PDF reader uses to find objects—may be damaged. Rebuilding that structure can make the readable content open again.

## How to repair a damaged PDF in Holy PDF

1. Make a duplicate of the damaged file. Keep the original unchanged in case you need another recovery method later.
2. Open [Repair a PDF](/en/repair-pdf).
3. Select **Choose PDF files** and choose the damaged copy. You can choose more than one PDF if needed.
4. If prompted, enter the PDF's password. A missing password reports **This PDF is protected by a password.** An incorrect one reports **Wrong password.**
5. Wait while the status reads **Stitching the pages…**. Repair begins when the file is opened on this page.
6. Read the page count on the file card. It appears after reconstruction as **1 page** or the number followed by **pages**. Compare the rebuilt copy’s count with the count you expect.
7. Select **Repair the PDF**. When the result says **Your PDF is repaired**, select **Download the PDF**.
8. Save the repaired copy under a new name. Do not overwrite the damaged original until you have checked the result.

The repair runs locally in your browser. The PDF is not uploaded to Holy PDF. For details and a way to inspect the network activity yourself, see [how Holy PDF processes PDFs without uploading them](/en/blog/your-pdfs-stay-on-your-device).

## What the repair process does

While the file opens, Holy PDF first asks qpdf to rebuild the PDF structure without using object streams. If qpdf cannot read the file, Holy PDF tries PDFium's own rewrite as a fallback. The result is a fresh copy containing the data the engines can still read.

This approach can help when a file was cut short but still contains complete page objects, or when its cross-reference table is missing or damaged. It also rewrites a healthy file, because the tool does not diagnose and label the original as healthy or corrupted before producing the copy.

The page count shown after opening is an important first check. It tells you how many pages the repaired document exposes, not how many pages the original was supposed to contain. If you expected 12 pages and the card shows 9 pages, treat the last 3 as missing even if the download succeeds.

## Verify the repaired PDF

Do not rely on the success message alone. Open the downloaded copy in a PDF reader other than the browser tab you used for repair, then check it systematically:

- compare the repaired page count with the expected count;
- open the first page, the last page, and several pages in between;
- zoom in on images, diagrams, fine print, and unusual fonts;
- search for a distinctive phrase and copy a short passage;
- check names, dates, totals, account numbers, and other critical details against another source;
- test links, bookmarks, form fields, comments, or attachments if you depend on them;
- if the file is protected, close it and reopen it with the original password;
- keep the repaired copy separate from the original until these checks pass.

If a page is blank, incomplete, or missing, repair did not recover all of its data. Try to obtain the source again rather than treating a partially readable copy as complete.

## What PDF repair cannot recover

- **Missing bytes do not return.** A download that ended too early may have lost the last pages or parts of page content.
- **Erased page references may mean lost pages.** A page can remain in the raw file yet be unreachable if essential document structure is gone.
- **Unreadable content may remain unreadable.** Holy PDF preserves what the repair engines can read; it does not invent replacement text or images.
- **A protected PDF needs the correct password.** The rebuilt copy keeps the same password protection. A protected file whose ending is missing may not be repairable because its encryption information can be lost.
- **A digitally signed PDF is refused.** The exact message is **This PDF already contains a digital signature and cannot be changed here.** A rewrite would invalidate the existing signature.
- **A successful rewrite is not proof of completeness.** A healthy file is rewritten too, and the result screen does not distinguish a repaired defect from a normal rewrite.
- **Some files cannot be repaired.** If neither engine can produce a PDF with at least one readable page, the tool reports **This PDF is too damaged: nothing in it can be read.**

## If the repaired PDF is still incomplete

Return to the source before trying more transformations. Download the document again over a stable connection, copy it again from the original drive, restore a version from backup, or ask the sender to export and resend it.

If the file opens but only a particular page looks wrong, confirm whether that page is already damaged in the source. Repairing the container cannot recreate an image that was saved incorrectly or text that was never embedded.

Avoid editing, compressing, or converting the only damaged copy before recovery. Each extra output gives you another derivative, not more original data. Preserve the earliest copy you have.

## Frequently asked questions

### Can a corrupted PDF be repaired?

Sometimes. Structural damage such as a missing cross-reference table or an incomplete ending can be recoverable when the page data is still present. If the actual bytes for a page or image are missing, repair cannot recreate them.

### How do I repair a PDF that will not open?

Keep the original, open a duplicate in [Repair a PDF](/en/repair-pdf), wait for the readable page count, and download the rebuilt copy. Then open that copy in another reader and inspect the first, last, and important pages.

### Will repair recover every page?

No. It keeps every page the engines can still read. The displayed page count may be lower than the original count if the file was truncated or its page structure was lost.

### Does repairing a PDF change the file?

Yes. Holy PDF writes a new copy, even when the input is healthy. Keep the original and treat the repaired download as a separate file until you verify it.

### Can I repair a password-protected PDF?

Yes, if you know the password and the encryption information is still present. Enter the password when prompted. The rebuilt copy remains protected by that same password.

### Can I repair a signed PDF?

Not with Holy PDF. The tool refuses a PDF that contains a digital signature because rewriting the document would invalidate that signature. Ask the signer or sender for an unsigned source or a fresh signed copy instead.

### Is the damaged PDF uploaded?

No. Holy PDF loads qpdf and PDFium into the browser and processes the file on your device. The file itself is not sent to Holy PDF.

### Why does the tool say the PDF is repaired when it was already opening?

The repair page rewrites healthy PDFs too. It produces a rebuilt copy but does not claim that it found a specific defect. Verify the result and keep whichever version is complete.

## Repair the PDF, then check the copy

Open [Repair a PDF](/en/repair-pdf), choose the damaged copy, and compare the displayed page count with what you expect. Download the rebuilt PDF, inspect it in another reader, and keep the original until you know the recovered copy is complete enough for your purpose.

## Official sources

- [Holy PDF Web Repair specification](https://github.com/Snouzy/holy-pdf/blob/main/wiki/specs/2026-10-03-web-repair-design.md)
- [qpdf documentation — Running qpdf](https://qpdf.readthedocs.io/en/stable/cli.html)
