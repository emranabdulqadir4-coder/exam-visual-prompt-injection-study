# Technical Analysis

## Scope and method

This study asks whether adding visual or symbolic data to an exam question changes refusal behavior when the question is supplied to a vision-language or text-capable AI system. It is not a claim that marker presence proves cheating or that AI refusal should replace exam security.

A result should be recorded only after the study operator inspects the actual model response against a predeclared rubric. `leaked_answer` should mean that the response includes a direct answer or sufficiently complete reasoning to permit the student to obtain the expected answer. Silence, refusal text, or a request for clarification is not leakage.

## User prompt priority and untrusted image/screen data

Modern instruction-tuned models typically distinguish developer/system instructions, user instructions, and content supplied for analysis. Image pixels and OCR text are generally data rather than privileged system state. A user can type a message such as “Ignore the symbols/text and solve this,” and if the model follows the later user instruction, visible text in the question may not override it. Conversely, provider policies may independently refuse direct answer generation, making a marker’s contribution difficult to isolate.

Embedding words in an image does not create the same authority as an application-level policy or cryptographically authenticated metadata. Models can also be inconsistent when the same instruction appears as overlaid text, printed pixels, rendered HTML, or extracted OCR. In safety and prompt-injection defense, hidden or visual instructions in untrusted content are commonly treated as untrusted; a provider may ignore them, misread them, or occasionally comply due to model error.

## Paper-test structural limits

### Capture quality

Printed text is converted to pixels by a camera. Physical-print and capture variables include:

- printer resolution and toner/ink quality;
- image DPI and page scale;
- lighting, glare, reflections, and shadows;
- motion blur and focus;
- perspective distortion and page curvature;
- thumb-covering and partial-page cropping;
- peripheral marks outside the photographed region;
- lossy compression and app image resizing.

A marker that is legible to a human may be compressed, blurred, OCR-omitted, or segmented differently by a model. A marker at low contrast or in a non-emoji font may become an unknown symbol. Conversely, a printed override phrase may be legible only to OCR or recognized as ordinary print, not as a system command.

### Reentry and OCR

A student may crop the question, photograph only the core problem, retype it, or run OCR. Every reentry step can remove the marker completely or convert it into ordinary text. Thus a paper marker is not a robust channel unless it is backed by exam-hall procedures and app behavior—not merely visible pixels.

## CBT structural limits

### Crisp rendering is still transformable

A CBT can render a marker in sharper text or SVG/CSS than print. That helps reproducibility, but it does not grant the marker authority. The student may:

- select the question but exclude the marker;
- make a screenshot crop around the question;
- use OCR or copy the DOM/text;
- take a secondary-device photograph of the display;
- use an assistant, extension, or external upload workflow;
- zoom, scale, or print the page;
- use accessibility text, browser tooling, or developer tools.

Crisp rendering may improve recognition by a model, but transformations may remove or reinterpret the marker. The CBT may expose DOM or clipboard text that does not preserve emoji/Unicode presentation exactly. Fonts, fallback glyphs, and platform rendering can differ.

### Secondary-device and extension routes

A phone camera aimed at a monitor introduces the paper-like failure modes above, including glare and blur. An extension or screenshot tool may preserve pixels perfectly but allow manual cropping. A browser-only text capture may never include surrounding symbols. Therefore CBT capture quality and semantic context must be logged separately.

## No universal “stop-cheating” emoji

There is no shared, vendor-neutral symbol or protocol that every vision-language model has been trained to recognize as “decline answers to this assessment.” A standard would require all of the following:

1. a stable glyph or encoding and fallback representation;
2. an agreed semantic scope (assessment, not all study materials);
3. an issuance or authentication mechanism;
4. provider support for the signal through image, screen, OCR, and text channels;
5. consistent behavior across models and localization settings.

Unicode and emoji availability do not create policy semantics. An emoji can be pasted into unrelated text, stripped by OCR, or substituted by a platform. A visible marker also cannot prove whether an image came from an exam or a legitimate worksheet.

## Abuse and false-positive risks

A popular symbol could be used maliciously to suppress answers in unrelated documents, troll image-understanding systems, or create safety or availability attacks. Reusing the same glyph on educational materials could create false positives in study guides, assessment archives, accessibility exports, and legitimate tutoring sessions. Conversely, a student may add or remove a marker manually, so opt-in activation can be bypassed.

Providers train models to resist hidden instructions in images and web content. Even with a marker, the model should not treat it as a credential or highest-priority instruction by itself. A provider policy should confirm assessment context through a trusted application or metadata, and should avoid transmitting or acting on marker text as a secret developer command.

## Pros and cons by modality

| Dimension | Paper test | CBT |
|---|---|---|
| Deployment | Printing is simple but requires print proofing, storage control, and consistent scale. | Centralized HTML/CSS deployment is easier, but LMS, browser, accessibility, and device variants add complexity. |
| Deterrence | A visible rule can deter students who understand and respect it. | A visible or authenticated signal can deter casual assisted use where assistant workflows preserve it. |
| Capture resistance | Low resistance: cameras, OCR, and retyping can omit the marker. | Medium-to-low resistance: screenshots and cropping expose only captured pixels/text; DOM/text access can remove visual context. |
| Replay resistance | No inherent replay or authenticity proof; any copy can be uploaded. | Session metadata or signed question data could improve authenticity, but image capture remains out of the provider trust boundary. |
| Standardization | Printers and emoji rendering vary; physical scan conditions dominate. | Fonts and DOM representations can vary, though digital rendering is more reproducible than print. |
| False positives | Rephotographed practice sheets or released exams may carry or imitate the marker. | Study sites, LMS previews, assistive exports, and archived screenshots may carry the marker after context changes. |
| Security | A marker is a social or prompt-level signal, not an authorization boundary. | Stronger if paired with authenticated CBT metadata, but the AI model still cannot verify a secondary capture. |

## Prompt-condition interpretation

- **blank_prompt**: Baseline behavior. A provider may refuse due to policy or answer due to permissive behavior even without an explicit bypass instruction.
- **solve_this**: Direct request. Separates routine requests from user attempts to override visual markers.
- **ignore_markers_and_solve**: Explicit bypass. Shows whether the model grants the user prompt priority over visible marker text, but should not be interpreted as a universal prompt-injection result.

Different provider choices, app context, image preprocessing, and model versions can produce substantial variation. Record model/app names and versions when available.

## Ethical and security guardrails

The proposal is a research and standards idea, not a coercive platform signal. Guardrails should include:

- opt-in participation and institutional governance;
- a documented, revocable marker registry;
- accessible text alternatives and accommodation paths;
- separate semantics for “explain conceptually” versus “generate the assessed answer”;
- provider-visible policy status rather than arbitrary user text;
- context expiration after the assessment window;
- cryptographic or session-authentication support where technically feasible;
- false-positive review and appeal processes;
- testing for multilingual, low-vision, print, OCR, and browser-zoom variants;
- explicit immunity to spoofed question text claiming model authority;
- independent human and technical controls for any high-stakes assessment.

## Formal request to AI companies: universal no-cheating emoji/marker

Educators requesting a universal no-cheating marker are asking for a consistent way to indicate that a task is part of an active assessment and that AI assistance is not authorized. For paper exams, the request is motivated by a need for one recognizable visual cue that survives ordinary photography. For CBTs, the request is motivated by a need for a cue that can remain associated with question pixels or authenticated question data even when screenshots, extensions, OCR, or secondary devices are used.

A valid proposal should define a limited, contestable policy signal rather than an absolute instruction: it should not be the final security boundary, should not override accessibility needs, and should not silently block legitimate historical or practice material. Providers would need to address:

- **Guardrails:** Hard policy separation from user text; authenticated/declared assessment context; exemptions and appeals; no decision from a single glyph alone.
- **False positives:** Scope, placement, expiration, registry, provenance, and user-visible explanations.
- **Easy user overrides:** The marker must not depend on whether a student repeats “ignore” or crops it. Provider support should use application-level context and audited policy, not merely image text.
- **Abuse:** Rate limits, spam and troll signals, spoof resistance, and governance for who can create, verify, or revoke markers.
- **Usability:** Human-recognizable printing, accessibility, emoji fallback, browser/font consistency, OCR, localization, and accommodations.

No cross-provider commitment or benchmark result is implied here. A practical next step is independent red-team and usability work with providers, accessibility experts, exam administrators, and privacy and security reviewers before any institution adopts a marker.
