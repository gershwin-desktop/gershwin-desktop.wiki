# Human Interface Guidelines

> [!NOTE]  
> This is a draft for discussion.

> [!WARNING]  
> Content in this document is still subject to change, and this document may be outdated. Refer to the [AppearanceMetrics.h](https://github.com/gershwin-desktop/gershwin-eau-theme/blob/main/AppearanceMetrics.h) file for the actual metrics currently used in the code.

## Overview

These guidelines define the precise spacing, sizing, and layout requirements for all visual elements. All UI developers must follow these guidelines when creating or modifying interface components.

The values for the metrics have been chosen for familiarity and interoperability with existing software.

## Window Dimensions

### Minimum Window Size

Every window should respect a minimum width and height to ensure usability:

- **Minimum Width:** 500px
- **Minimum Height:** 100px

## Content Margins

The spacing between window edges and content establishes visual hierarchy and improves readability.

- **Top Margin:** 15px from the top edge of the window
- **Side Margins:** 24px from the left and right edges
- **Bottom Margin:** 20px from the bottom edge

These margins must be respected for all primary content containers.

## Icons

Dialog and alert icons maintain a consistent size:

- **Icon Dimensions:** 64 × 64px
- **Position:** 24px from the left edge, 24px from the top edge

When icons are present, text content begins at 104px from the left edge (accounting for the 24px left margin, 64px icon width, and 16px gap).

## Text Elements

### Text Positioning

When an icon is present in a dialog or alert, text must be positioned at **104px from the left edge** to maintain proper alignment.

### Text Spacing

Vertical spacing between multiple text elements (such as title and message) shall be **8px**.

## Controls and Buttons

### Standard Button Sizing

- **Normal Button Height:** 20px
  - Resize any buttons requested between 19–24px to exactly 20px
  - Use for primary actions and standard controls
  
- **Small Button Height:** 17px
  - Resize any buttons requested between 14–18px to exactly 17px
  - Use for secondary or compact layouts

- **Minimum Button Width:** 69px
  - All buttons must be at least this wide unless constrained by layout requirements

### Button Spacing

- **Vertical Spacing Between Buttons:** 12px
- **Horizontal Spacing Between Buttons:** 10px

### Button Placement

In dialogs and alerts:

- The default button (typically "OK") shall be positioned in the lower-right corner
- A "Cancel" button, if present, shall be positioned to its left
- Additional alternate buttons shall follow the Cancel button, proceeding leftward
- Maintain a minimum of 12px horizontal spacing and 10px vertical spacing between all adjacent buttons

## Radio Buttons and Checkboxes

### Standard Size

- **Dimensions:** 18 × 18px
- **Line Spacing:** 20px baseline-to-baseline
  - This provides 7px of visual separation between stacked controls
  
### Small Size

- **Dimensions:** 14 × 14px
- **Line Spacing:** 18px baseline-to-baseline

### Label Placement

Text labels for radio buttons and checkboxes shall be positioned **8px** from the associated control.

## Text Input Fields

- **Field Height:** 22px
- **Selection Rectangle Height:** 16px when text is selected

### Focus Ring

When a text input field has keyboard focus, a dark, translucent focus ring appears around the outside edge:

- **Top Width:** 2px
- **Side and Bottom Width:** 3px each

## Tabs

- **Standard Tab Height:** 30px
- **Small Tab Height:** 25px

## Scrollbars

- **Width:** 11px

Scrollbars in single-view document windows should have no space between the window edge and the scrollbar.

## Spacing Guidelines

All spacing between dialog and control elements shall be a multiple of 4px. The following spacing units establish visual consistency:

### Spacing Units

- **8px:** Between a control and its text label or icon
- **12px:** Horizontal spacing between push buttons, pop-up buttons, and text input fields; also used vertically between tab controls and the window top
- **16px:** Between group box edges and enclosed controls; between primary control groups; and between the window top edge and the topmost controls
- **20px:** Between the window bottom edge and enclosed controls; among control groups without group boxes; and between radio button or checkbox label baselines
- **24px:** Between window edges and enclosed controls; and between inset tab pane edges and window edges

### Control Group Spacing

- **Between Primary Groups:** 20px of vertical spacing
- **Between Subgroups:** 16px of vertical spacing
- **Vertical Spacing:** Determined by the tallest control in the row

### Layout Principles

- Use spacing to group related controls rather than relying on group boxes; this reduces visual clutter
- Maintain a center-biased layout approach rather than left-biased positioning
- No control or label shall be positioned within 16px of a group box's borders
- Avoid horizontal dividing lines in dialogs and alert panels; use spacing alone to separate content areas

## Fonts

### System Font – Regular, 13pt

Used for:
- Message text in dialogs
- Default font for lists and tables
- General-purpose body text

### System Font (Emphasized) – Bold, 13pt

Use sparingly for:
- Titling groups of settings without a group box
- Emphasis on important information

### Small System Font – Regular, 11pt

Used for:
- Informative text and secondary content
- Headers in lists and tables
- Help tags and hints
- Additional contextual information in preferences windows

### Small System Font (Emphasized) – Bold, 11pt

Use when emphasis is needed for small system font text, maintaining the same usage patterns as the regular small system font.

### Application Font – Regular, 13pt

Used as the primary font throughout applications for main content and interface text.

### Label Font – Regular, 10pt

Used for:
- Labels adjacent to controls (sliders, icon bevel buttons)
- Very limited use in dialogs; prefer larger system fonts instead

## Visual Presentation

### Group Boxes and Separators

Do not use horizontal lines or dividers in dialogs and alert panels. Instead, rely on spacing to visually separate content areas and establish hierarchy.

### Icon Support

When buttons or controls contain icons, they may exceed standard height requirements as needed to accommodate the icon artwork. The specified button heights serve as baseline requirements for text-only buttons.

## Implementation

All spacing, sizing, and layout values defined in these guidelines must be used wherever possible. The Eau theme encodes the metrics in the [AppearanceMetrics.h](https://github.com/gershwin-desktop/gershwin-eau-theme/blob/main/AppearanceMetrics.h) file.

Consistency across the Gershwin interface depends on strict adherence to these guidelines. When in doubt, refer to this document or consult with the  team before implementing new UI elements.