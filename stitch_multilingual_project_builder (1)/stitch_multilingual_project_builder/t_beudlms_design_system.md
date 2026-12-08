---
name: "T&BEDU LMS Studio Mint"
description: "Clean Paper Mint design system for T&BEDU LMS, a private invite-and-approval video sharing platform with custom domain publishing."
---

## Overview

T&BEDU LMS Studio Ivory & Pine is a refined, editorial light-mode design system inspired directly by the T&B academy emblem. It pairs a warm ivory paper canvas (`#F7F6F2`)—echoing the cream serif lettering of the logo—with deep academy pine green (`#133625`) for primary controls and warm brass (`#8A5A19`) for status badges and domain highlights.

The interface balances two distinct user modes—focused, distraction-free video playback with a custom YouTube-compatible player for approved members, and structured, high-clarity domain & member management for administrators—while keeping typography, spacing, and surface hierarchy consistent across every screen.

## Colors

The palette is derived from the T&B academy logo: deep pine green (`#133625`) for primary actions and player controls, warm ivory (`#F7F6F2`) for surfaces, and muted brass (`#8A5A19`) for pending-approval and domain accents.

- **Primary (`#133625`):** Matches the T&B emblem circle; used for primary actions, active player progress, and domain publishing.
- **Secondary (`#8A5A19`):** Warm academic brass used sparingly for status pills, pending member indicators, and category labels.
- **Surface Hierarchy (`#F7F6F2` -> `#FFFFFF`):** Elevated cards sit on pure white (`surface-container-lowest`) over a warm ivory background (`surface`) with subtle sage-taupe outlines.

```yaml
colors:
  primary: "#133625"
  on-primary: "#FFFFFF"
  primary-container: "#1E4B35"
  on-primary-container: "#DCECE2"
  secondary: "#8A5A19"
  on-secondary: "#FFFFFF"
  secondary-container: "#F4E4CE"
  on-secondary-container: "#4A2D05"
  tertiary: "#6D3B47"
  on-tertiary: "#FFFFFF"
  error: "#BA1A1A"
  on-error: "#FFFFFF"
  error-container: "#FFDAD6"
  on-error-container: "#93000A"
  background: "#F7F6F2"
  on-background: "#191C1A"
  surface: "#F7F6F2"
  surface-dim: "#DCDAD3"
  surface-bright: "#FFFFFF"
  surface-container-lowest: "#FFFFFF"
  surface-container-low: "#F1EFEA"
  surface-container: "#EAE8E2"
  surface-container-high: "#E4E2DC"
  surface-container-highest: "#DDDAD3"
  on-surface: "#191C1A"
  surface-variant: "#DCE5DE"
  on-surface-variant: "#3D4640"
  outline: "#6B726D"
  outline-variant: "#C2C7C1"
  inverse-surface: "#1B241F"
  inverse-on-surface: "#F1EFEA"
  inverse-primary: "#89C9A5"
```

## Typography

**Plus Jakarta Sans** provides crisp geometric headings and brand marks, **Noto Sans KR** ensures clean Hangul legibility across body copy, forms, and tables, and **IBM Plex Mono** renders custom video domain slugs, timestamps, and embed codes with tabular precision.

```yaml
typography:
  display-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 48px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Noto Sans KR"
    fontSize: 22px
    fontWeight: 700
    lineHeight: 30px
    letterSpacing: -0.2px
  title-lg:
    fontFamily: "Noto Sans KR"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  title-md:
    fontFamily: "Noto Sans KR"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Noto Sans KR"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Noto Sans KR"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Noto Sans KR"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Noto Sans KR"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "IBM Plex Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
```

## Layout & Spacing

The layout uses a responsive **Max-Width Grid** (`max-w-7xl`, 1280px) on desktop with 24px gutters and collapses cleanly to a single-column **Fluid Grid** with 16px page margins on mobile (`< 768px`). A strict 4px/8px spacing scale governs internal component padding and section rhythm.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 48px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy relies on **Tonal Layering** combined with **Low-Contrast Outlines** (`1px solid outline-variant`) and soft ambient shadows (`0 8px 24px -4px rgba(24, 28, 27, 0.06)`) reserved for the main video player stage, floating modals, and primary cards.

## Shapes

Media containers, video thumbnails, and management panels use crisp `12px` (`md`) rounded corners, while interactive buttons, filter chips, and status badges use `9999px` (`full`) pill shapes for immediate visual distinction between content frames and controls.

```yaml
rounded:
  sm: 6px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Interactions are crisp and purposeful: button hovers and tab switches resolve in `120ms`, while modal overlays and player transitions decelerate smoothly over `220ms`. Respect `prefers-reduced-motion` and animate only `transform`, `opacity`, and color properties.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Direct, trustworthy, and clear in Korean. Avoid hype or vague phrasing; state actions and access rules plainly (e.g., "관리자 승인 대기 중", "전용 도메인 복사").
- **Terminology:** Consistently use "전용 도메인" for generated video links, "더미 플레이어" or "전용 플레이어" for the embedded player, and "승인 회원" for approved users.
- **Action labels:** Use verb-noun Korean phrases ("영상 등록 및 도메인 생성", "가입 승인", "도메인 복사") rather than generic labels ("확인", "제출").
- **Numbers & dates:** Use `tabular-nums` for view counts, video durations, and registration dates (`YYYY.MM.DD`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
