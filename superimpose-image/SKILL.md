---
name: superimpose-image
description: Apply supplied artwork, text, or patches to an existing image through a confirmed, non-destructive local edit. Use for overlays, local replacements, or removals that must preserve every original pixel outside the approved regions, including protected people, labels, and diagram markers.
---

# Superimpose Image

## Lock by default

Start from the exact original image the user selects. Every existing pixel is locked by default. Preserve people, faces and smiles, poses, proportions and anatomy, acupoint locations and markers, names and codes, labels, leader lines and arrows, layout, background, colors, and typography. An element stays protected even if it intersects the proposed region unless the user expressly authorizes changing that element. Use an exclusion in the editable mask to protect it, or clarify the overlap before proceeding.

Work on a copy or with separate layers. Full-image regeneration requires explicit authorization for the whole image and a new confirmation of that scope. A request to fix one region gives no permission to regenerate the base.

## Define the editable area for each image

The user can authorize any location or shape on the original, including the top, bottom, center, a margin, an irregular outline, or several separate areas. Determine the region from the current user's directions or markings. Examples and previous images carry no authorization for a new image. If a direction such as “at the top” leaves the limits unclear, ask the user to mark the area or identify its edges using nearby features. When there are several areas, establish each boundary and which edit belongs there. Keep the pixels between them locked.

## Ask one question at a time

Match the user's language. Use natural Cantonese in Traditional Chinese for Cantonese, standard Traditional Chinese for formal written Chinese, or English. If the user requests both languages, present the same question in both. Whenever an instruction needed for the edit is missing, ambiguous, or conflicting, ask one focused question about it and wait for the answer before asking the next. Use the interview for follow-up clarifications as well as the initial brief. Skip fields already clear from the brief or attachments. A single, clearly identified original needs no extra base question. The lock is the default and needs no separate question.

| When to ask | 廣東話（繁體） | English |
| --- | --- | --- |
| The original is missing or ambiguous | 邊張先係要保留嘅原圖？如果未上載，可以直接傳畀我。 | Which image should I preserve as the original? You can attach it if it’s missing. |
| The editable area is unclear | 原圖入面，邊個範圍可以改？如果有幾處，可以喺原圖副本逐個圈出嚟。 | Which area of the original may I edit? You can mark each area separately on a copy. |
| The location is known but its edge is unclear | 你講嘅「頂部」要改到邊度為止？可以用圖上嘅文字或者圖案做記號。 | Where should the area you called “the top” end? You can use nearby text or artwork as a boundary. |
| It is unclear which edit belongs to a particular area | 你圈住嘅呢一處，要用邊份素材？ | Which supplied material should go in this particular marked area? |
| The operation is unclear | 呢個範圍你想加嘢、換走原有內容、移除一樣嘢，定係疊加另一張圖嘅指定部分？ | What should I do inside that area: add something, replace it, remove something, or overlay a selected part of another image? |
| The exact overlay content is missing | 你想我用邊份確實素材？可以貼上要照用嘅文字，或者傳嗰張素材圖。 | What exact material should I use? Paste the final wording or attach the overlay image. |
| The source crop is unclear | 你想我用素材圖嘅邊一部分？ | Which part of the supplied image should I use? |
| The placement is unclear within the editable region | 呢份素材要貼喺修改範圍入面邊個位置？ | Where within the editable region should I place this material? |
| A removal leaves an unclear background | 移除之後，嗰個位置要用咩底色或者補圖？ | What background or patch should fill the area after removal? |
| An output requirement is genuinely unresolved | 你需要咩交付格式？如果冇指定，我會交原尺寸嘅無損圖片。 | What format do you need? By default, I’ll deliver a lossless image at the original dimensions. |

Adapt the wording to the current image. Ask for alignment, size, opacity, font, or other details only when a wrong assumption would affect the intended result. Use the exact supplied asset, crop, and text. When an image might be either a reference or the actual overlay, clarify its role. Never infer missing label wording, translate supplied copy, or invent missing overlay material. A marked-up copy can specify the region while the clean original remains the base.

## Summarize and confirm

Inspect the actual files first. Identify the original and, for each editable area, its boundary, any protected exclusions, the operation, the exact overlay or fill, and its placement. State the output. Use a short summary. When a boundary is hard to describe, show a separate outline or mask preview for confirmation. State any export or tool limitation that affects the requested result before asking for approval.

- **廣東話（繁體）** 「我會用 [原圖]，只喺 [指定範圍] 用 [指定素材] 做 [改動]，保留 [鎖定部分]，另存做 [交付格式]。可以照呢個方案做嗎？」
- **English** “I’ll use [original], apply [operation] with [exact material] only within [approved areas], preserve [locked elements], and save a separate [output]. Should I apply this plan?”

Wait for explicit confirmation before applying the edit. If the user changes the base, boundary, material, operation, or an output choice that affects preservation, summarize the revised scope and confirm it before applying. Approval is specific to the summarized plan.

## Composite and verify

1. Keep the original file untouched. Work at its displayed pixel dimensions and orientation. Start from its decoded pixels and preserve the color profile and transparency where applicable. Use a lossless export, normally PNG, if it preserves the source pixel precision and color. Keep a layered copy when requested and supported.
2. Create a binary mask at full canvas size from all confirmed areas, with approved pixels enabled and protected pixels disabled, including the space between separate areas. Composite the exact supplied content with explicit placement, raster masks, and alpha blending. Render supplied text with a font that supports every glyph, including Traditional Chinese as needed. Limit scaling, fills, antialiasing, and shadows to the approved region. Keep overlay opacity separate from the binary authorization mask. Copy original pixels outside the mask directly into the final composite.
3. Save as a new file and reopen that actual export. Align it to the same displayed coordinate system as the original without resampling. Compare every pixel outside the confirmed mask at source precision in equivalent decoded channels, including alpha if present. Count a pixel as changed if any channel differs. Also check dimensions, orientation, and color interpretation. Check the intended change visually, including text, edges, and whether the overlay matches the approved placement.
4. Require **zero changed pixels outside the approved mask**. If the comparison fails, correct the export or compositing method within the same approved scope and verify again. If the available tools cannot preserve or compare the locked pixels, stop and explain the limitation. Offer a method that supports both if one is available. If verification becomes impossible after export, report that the export is unverified and withhold any pixel-perfect claim. If a requested format introduces changes outside the mask, deliver it as a separate export only if the user agreed to it, and report its verification result separately from the lossless master.
5. Deliver the new file and report what changed and the actual verification result. Use wording such as “Verified 0 changed pixels outside the approved region” or「已逐像素比對，核准範圍以外有 0 個像素改動。」Use “pixel-perfect” only for the precise scope verified. Visual inspection alone does not establish identical pixels.

## Teaching diagrams

Flag suspected medical or anatomical inaccuracies separately from the edit. Point to the specific marker, label, or region and distinguish a suspected issue from a verified one. Leave medical content as supplied unless the user explicitly approves a specific correction under a separate confirmed scope. A pixel comparison establishes preservation only.

For an acupoint teaching diagram, place a supplied update only in the area the user points to, such as a particular legend or caption. Keep the illustrations, smiles, acupoint markers, labels, and leader lines locked. If a leader line crosses the edit boundary, protect it in the mask or ask the user one focused question about the overlap.
