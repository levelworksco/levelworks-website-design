# Levelworks Website Brand Guidelines

- **Status:** Draft — for workflow testing only after design team review; not approved for production
- **Owner:** Levelworks Design Team (proposed)
- **Version:** 0.3 (website-specific revision)
- **Website:** https://www.levelworks.co/
- **Template:** https://stem-template.webflow.io/
- **Source review recorded in the supplied document:** 14 December 2026 — Levelworks Webflow colour and font variables, selected global typography and button styles, and public website content. These values have not been independently reverified in this revision.

## 1. Scope and design foundation

Use these guidelines to design new Levelworks website pages in Figma using the existing Levelworks website design language and Stem Webflow template. Do not apply Levelworks branding to client projects unless explicitly requested.

The existing Levelworks website and approved Levelworks Figma components establish the visual and structural baseline. Stem provides additional section layouts, components, responsive patterns and implementation references. Adapt Stem's visual styling to Levelworks, not the other way around.

Reuse approved Levelworks components first, adapt suitable Stem components second, and propose new reusable components only where neither is suitable. The user-directed test overrides are to use Orange (#F58635) as the primary colour and exclude the former Dark Tone (#1F271B), including its opacity variants, from new or edited design content. Do not retroactively alter unrelated approved designs. These overrides and proposed conventions require approval before production use.

## 2. Brand colours

### 2.1 Colour foundations

| Brand token | Value | Website usage | Source / status |
|---|---|---|---|
| Orange | #F58635 | Primary actions, selected controls and brand emphasis | Webflow; primary role user-directed for testing |
| Light Tone | #F8F6F2 | Default page background | Webflow |
| Mid Tone | #EAE3D7 | Supporting sections and containers | Webflow |
| White | #FFFFFF | Cards, elevated surfaces and text on black | Webflow |
| Black | #000000 | Primary text, icons and neutral contrast | Webflow; role proposed |
| Border - Neutral | #000000 at 20% opacity | Decorative dividers and borders on light surfaces | Proposed replacement |
| Border - White | #FFFFFF at 20% opacity | Decorative dividers and borders on dark surfaces | Webflow |
| Light Tone - Text | #F8F6F2 at 85% opacity | Supporting text on black | Webflow |
| Light Tone - Faded | #F8F6F2 at 15% opacity | Subtle overlays on black | Webflow |
| White - Faded | #FFFFFF at 60% opacity | Muted elements on black; verify contrast | Webflow |
| Black - Faded | #000000 at 60% opacity | Secondary text on light surfaces where contrast permits | Proposed replacement |
| White - Extra Faded | #FFFFFF at 10% opacity | Decorative overlays on black | Webflow |

### 2.2 Colour usage rules

- Use Orange (#F58635) for primary filled buttons, selected controls and deliberate brand emphasis. Use Black (#000000) for text and icons on Orange; white text on Orange does not meet normal-text contrast requirements.
- Do not use the excluded Dark Tone (#1F271B) or its derived opacity variants in any new design, variable, text style, fill, stroke or icon.
- Use Light Tone as the default canvas, White for cards and Mid Tone for supporting containers. Use approved existing dark sections as layout references, adapting colours to the permitted palette for new work.
- Do not use Orange for ordinary body text or as the sole focus or selection indicator on light backgrounds. Provide a contrasting border, icon or other indicator where needed.
- Preserve decorative opacity values. Low-opacity borders must not be the only visual indication of interactive controls where contrast is insufficient.
- Check contrast on the actual composited background: at least 4.5:1 for normal text and 3:1 for large text and relevant non-text UI boundaries and states, subject to WCAG exceptions.
- For undefined functional colours (error, success, warning, focus, disabled), inspect the existing Levelworks and Stem patterns, verify contrast, and document proposed values for review. Do not introduce unrelated brand accents or invent approved brand tokens.
- Light backgrounds are the default. Dark sections are permitted within the defined palette; a full dark-mode theme is not specified.

## 3. Typography

### 3.1 Typeface families

| Role | Family | Evidence in supplied document |
|---|---|---|
| Main font | BDO Grotesk | Webflow Main Font variable and body style |
| Serif font | Hedvig Letters Serif | Webflow Serif Font variable and Heading Four / Serif combo class |

### 3.2 Website typography — observed desktop classes

| Style | Size | Line height | Weight | Letter spacing |
|---|---:|---:|---|---|
| Display Heading | 102px | 105% | CSS 400; variable wght 375 | -2% |
| Heading One | 64px | 115% | 400 | -2% |
| Heading Two | 51px | 120% | 400 | -2% |
| Heading Three | 40px | 120% | 400 | -2% |
| Heading Four | 25px | 140% | 400 | Not specified |
| Body | 16px | 150% (24px) | 400 | Not specified |
| Button | Not specified | Not specified | 500 | Not specified |

These are recorded Webflow class declarations, not a claim that every live page uses these values or that they form a complete responsive type scale. Verify actual usage, breakpoint overrides, font weight settings and line wrapping against the Levelworks implementation before creating or updating shared styles.

### 3.3 Typography rules

- Use BDO Grotesk for standard website typography, including display headings, section headings, body text, navigation, buttons, forms and labels.
- Follow the existing Levelworks website type scale and responsive styles rather than introducing a separate type hierarchy.
- Default to regular (400) for body and headings and medium (500) for buttons and emphasis where supported. Preserve the observed display variable weight setting if verified and supported in Figma.
- Reserve Hedvig Letters Serif for editorial headings, quotations and selected expressive statements consistent with existing Levelworks pages. Do not use it for buttons, navigation or form fields.
- Verify font families and required weights in the target Figma environment. Never silently substitute fonts; report unavailable fonts and request approval for substitutions.
- Use reusable Figma text styles. Keep text editable and do not flatten it into images or vectors.

## 4. Visual direction and website layout

The following conventions are proposed for website workflow testing, informed by Levelworks' existing visual foundations:

- Aim for a calm, professional, approachable and restrained appearance.
- Establish hierarchy through typography, whitespace, contrast and clear section composition rather than excessive decoration.
- Use meaningful headings, concise labels and clear, action-oriented language.
- Reuse approved Levelworks logos, imagery, icons and brand assets. Do not reconstruct or recolour the logo without approval.
- Match the existing website's section spacing, container widths, alignment, grid, button styling, borders, radius and imagery treatments. Inspect actual values rather than inventing them.
- Prefer existing Levelworks section layouts. When adapting Stem, preserve suitable section anatomy, responsive behaviour, component structure and interaction patterns, while applying Levelworks styling.
- Avoid introducing unrelated visual languages, unnecessary component variations, decorative treatments or layouts that would be difficult to implement in the existing Webflow project.
- Verify desktop and mobile layouts, including intermediate breakpoints as needed, against the adapted Levelworks styles. The supplied source does not establish exact responsive tokens.

## 5. Figma implementation

Before designing, read this file, `website_design_tokens.md`, `../02_Stem_Template/stem_overview.md`, `../02_Stem_Template/layout_and_responsive_rules.md`, `../03_Levelworks_Design_System/figma_library.md`, `../03_Levelworks_Design_System/component_mapping.md`, and `../04_Design_Workflow/figma_instructions.md` as relevant to the task.

- Inspect the target Figma file for existing Levelworks variables, text styles, components, section templates and available Stem library instances.
- Reuse compatible variables, styles and component instances rather than creating duplicate resources. Preserve component anatomy, properties, states and interactions.
- If no compatible variables exist, propose a local `Levelworks / Brand` collection for primitives and semantic aliases. Reuse it for subsequent tasks once approved.
- Keep primitive colours separate from semantic website roles. Example naming (proposed): `color/brand/orange`, `color/brand/black`, `color/brand/light-tone`, `color/brand/mid-tone`, `color/brand/white`, `color/semantic/action-primary`, `color/semantic/action-primary-text`, `color/semantic/page-background`, `color/semantic/text-primary`, `color/semantic/surface-card`.
- Bind component fills, strokes and text colours to appropriate variables; apply approved text styles. Do not introduce a separate palette or typography system.
- Use native editable Figma elements, Auto Layout, responsive sizing, meaningful layer names and component instances wherever supported.
- Maintain a mapping to the corresponding existing Levelworks or Stem Webflow section, component, class or variable where verified. Record unmapped elements instead of inventing identifiers.
- Do not change published component masters, shared tokens, approved pages or unrelated frames without explicit approval. If local styling is not supported, report the limitation before detaching or recreating a component.
- Do not add a new font or brand colour merely to fill a missing specification.

## 6. Validation and completion report

Before completing a design, report Passed, Failed, Not Applicable or Unable to Verify for each relevant check:

- [ ] Orange (#F58635) is the primary colour and Black is used for its foreground in new or edited designs.
- [ ] No excluded Dark Tone or its opacity variants appear in new or edited design content.
- [ ] Brand colours, opacity values and semantic variable bindings are correct.
- [ ] BDO Grotesk is applied to standard website typography and Hedvig Letters Serif only to suitable editorial content, if any.
- [ ] Website type scale, section spacing and visual hierarchy follow verified Levelworks patterns.
- [ ] Existing Levelworks and Stem component structures, states and responsive behaviours are preserved wherever suitable.
- [ ] Actual Figma variable bindings, text styles and editable elements are verified.
- [ ] Text and interactive element contrast are verified.
- [ ] Desktop/mobile layouts and Webflow implementation compatibility have been reviewed.
- [ ] No unrelated colours, silent font substitutions or unintended modifications to existing components or frames.

Report the repository path and revision accessed, Figma file/frame link, font availability, components reused or adapted, proposed new components or tokens, Webflow mapping gaps, deviations and remaining validation. If a check cannot be performed with the available tools, mark it Unable to Verify rather than Passed.

## 7. References and limitations

- Levelworks website: https://www.levelworks.co/
- Levelworks accessibility statement: https://www.levelworks.co/web-accessibility
- Stem template: https://stem-template.webflow.io/
- Levelworks website design repository: `levelworks-website-design`
- Website token inventory: `01_Brand_Guidelines/website_design_tokens.md`
- Stem catalogue: `02_Stem_Template/section_catalog.md`
- Figma library and component mapping: `03_Levelworks_Design_System/`
- Agency brand and accessibility standards: authorized copies or links from `design-knowledge/00_Agency_Knowledge/`, where available.

The supplied document records values from the connected Webflow project, which may include unpublished or legacy styles. A complete brand manual, actual Figma font availability, live computed styles at every breakpoint, logo specifications, spacing and shape tokens, and a complete set of functional colours have not been verified. This revision preserves the recorded values and user-directed test overrides; the neutral replacements, semantic naming, and implementation conventions remain subject to design team review before production use.
