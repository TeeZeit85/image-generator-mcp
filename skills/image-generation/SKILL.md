---
name: image-generation
description: Generate, edit, or restyle images via the image-generator MCP server, with a choice of current image models (GPT Image, Gemini/Nano Banana, FLUX, Seedream, Recraft and more through OpenRouter). Use whenever the user asks for an image, picture, illustration, logo, icon, mockup visual, hero graphic, thumbnail, texture, product shot, avatar, or asks to change/extend/upscale/remove something from an existing image. Also use when a task needs placeholder or asset imagery for a project.
---

# Image generation

Images are produced by the `image-generator` MCP server. Three tools:
`generate_image`, `edit_image`, `list_image_models`. It runs on OpenRouter or
directly on OpenAI; `list_image_models` on OpenRouter says "OpenRouter" or
starts with `Default: openai/…`.

## Choosing a model

Never offer or name models from memory: new ones appear every few weeks. The
live list from `list_image_models` is the only source.

**1. The user named a model** ("mit Flux", "nimm Nano Banana"): use it, don't
ask. If it is not a full id, call `list_image_models` with `search` and take the
newest match that fits the job.

**2. The user started `/image-generation` or asked to choose**, without naming a
model: let them pick before generating.

- Call `list_image_models` with `picker: true` (plus `editable: true` when there
  is an input image). It returns the newest models of each provider with date
  and abilities.
- Ask with `AskUserQuestion`, in the user's language, with 4 options:
  - first the `Default` model, marked as recommended,
  - then three from *different* providers that suit this image.
- Label = readable name. Description = the full id, the release date, and what
  the list says it can do (edit, transparent, 4K), and the price per image.
  If the list marks a price `ESTIMATE`, say so ("ca. … , Schätzung"). Do not
  invent strengths or prices the list does not show.
- Mention that any other model can be typed under "Other", and show the whole
  picker list if they ask for more.
- A recent date with a low version number (e.g. `recraft-v2` next to `v4.1`) is
  an old model listed late. Do not offer it as new.

**3. Anything else** (you need an asset inside a larger task, or the user is just
asking for a picture in passing): leave `model` unset. The server takes the
newest gpt-image. Say which model was used.

Keep the chosen model for the rest of the conversation, drafts and finals alike,
until the user changes it. Pass it as the full id in `model`.

### On OpenRouter

- Size via `aspect_ratio` (`"16:9"`) and `resolution` (`"2K"`) where the model
  lists them; a `WIDTHxHEIGHT` size is converted to the nearest ratio.
- Abilities differ per model. Unsupported params are dropped and reported as
  `Adjusted: …` lines — read them, and tell the user if it changes the result.
- **No mask / inpainting.** `edit_image` sends the inputs as references; describe
  the region to change in the prompt.
- The result shows the real cost. Mention it.

### Directly on OpenAI

`picker` has no effect; `list_image_models` shows what the key can use. Only
OpenAI models are available, so offer those.

## The two-pass workflow

Generation is billed per image and high quality is several times the price of
low. For anything non-trivial:

1. **Draft** — `quality: "low"`, small size. Show the user, confirm the
   composition is right.
2. **Final** — same prompt, `quality: "high"`, the real size.

Skip the draft pass only for one-off throwaway images or when the user is
clearly in a hurry.

## Writing the prompt

These models reward long, concrete prose over keyword soup. Cover:

- **Subject** — what it is, in detail.
- **Composition** — framing, camera angle, what's in fore/background.
- **Style/medium** — photograph, 3D render, flat vector, watercolour, and so on.
  Name a lens and lighting for photographs.
- **Palette and mood.**
- **Text** — any words that must appear go in the prompt **verbatim, in quotes**.
  Say where they sit. Keep it short; long strings still come out garbled.
- **Negatives** — state them positively where you can ("an empty desk" beats
  "no clutter").

Do not silently rewrite what the user asked for. Add craft detail, keep intent.

## Sizes and format

- `1024x1024` square, `1536x1024` landscape, `1024x1536` portrait — the safe set
  for every model.
- `background: "transparent"` with `output_format: "png"` (or `webp`) for logos,
  icons, stickers and anything that gets composited. Not every model can do it:
  pick one marked `transparent` in the picker list.
- `output_format: "jpeg"` for photographic images headed for the web.

## Where files go

`output_dir` defaults to `~/Pictures/claude-images`. **When the image belongs to
a project, pass the project's own asset directory as an absolute path** — e.g.
`<project>/public/images`, `<project>/src/assets`, `<project>/static/img`.

Look at what the repo already does before inventing a folder: check for an
existing assets directory, and how images are referenced in the code. A
generated image that the build cannot find is worthless. Pass `filename` too
whenever code will reference the image by name — otherwise it gets a timestamped
slug that nobody wants in a source file.

The default only applies when you pass nothing, so pass something on almost
every project task.

## Editing existing images

`edit_image` covers three jobs:

- **Whole-image edit** — one input image plus an instruction ("make it winter").
- **Inpainting** (OpenAI only, not on OpenRouter) — add a `mask`: a PNG with an alpha channel, same dimensions as
  the input, where **transparent pixels mark the area the model may repaint**
  and opaque pixels are preserved. If you need to build a mask, write a small
  Python/Pillow or ImageMagick script; macOS `sips` cannot author alpha masks.
- **Reference composition** — several input images plus a description of how to
  combine them ("place the bottle from image 1 on the table in image 2").

Use `input_fidelity: "high"` when faces, logos or fine detail must survive the
edit (OpenAI only).

## After generating

Each call returns the saved path plus a downscaled inline preview. **Look at the
preview.** If it misses the brief, say what is wrong and iterate on the prompt
rather than handing the user something you can see is off. Set
`return_preview: false` only for bulk generation you are not going to review.

Report the file path to the user. Never claim an image is "generated" until a
tool call has returned a path.

## Content limits

The API refuses sexual content, graphic violence, and images of real public
figures. Real-person likenesses and trademarked characters will often be
rejected. If a generation is refused on content grounds, relay that plainly and
offer a reframing — do not try to slip the same request past the filter with
euphemisms.
