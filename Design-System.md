# Design System

GhostDeck uses **STEALTH** — a luxury-minimal aesthetic with an anime cel-shaded
identity, built from consistent design tokens and a set of reusable SwiftUI
effect modifiers. All visuals are theme-adaptive and accessibility-aware.

## Color tokens

| Token | Value | Usage |
|-------|-------|-------|
| Electric Cyan | `#00D4AA` | Primary accent, active states, MCP status |
| Deep Violet | `#6C63FF` | Secondary accent, fleet/mesh indicators |
| Warning Amber | `#FFB347` | Warnings, legendary rarity |
| Error Red | `#FF4757` | Errors, destructive actions |
| Success Green | `#2ED573` | Success states, uncommon rarity |
| Idle Gray | `#808080` | Inactive/offline states |

- **Ink outlines:** 2.5pt standard, 3.5pt bold
- **Dark/Light mode:** adaptive backgrounds via `NSColor(name:)` appearance callbacks

## Effect modifiers

Eight reusable effect modifiers live in `Sources/GhostDeckApp/Design/`:

| Modifier | API | Effect |
|----------|-----|--------|
| NeonGlow | `.neonGlow(color:intensity:animated:)` | 3-layer stacked shadow with optional breathing pulse |
| HoverGlow | `.hoverGlow(color:)` | Shadow + `scale(1.01)` lift on hover |
| PulseRing | `.pulseRing(trigger:)` / `.pulseRingContinuous()` | Expanding ring stroke for status indicators |
| GlitchEffect | `.glitchOnChange(of:)` | RGB split displacement on state changes (0.12s) |
| CyberTransitions | `.cyberSlide` / `.cyberExpand` / `.cyberFade` / `.cyberWipe` | Custom `AnyTransition` definitions |
| ScanLineOverlay | `.scanLines()` / `.scanLinesSubtle()` | CRT scan lines with a scrolling highlight band |
| SpeedLineBackground | `SpeedLineBackground(color:)` | Canvas radial speed lines for launch/action bursts |
| DataStreamEffect | `DataStreamIndicator(color:)` | Matrix-style scrolling hex characters |

Global styles: `InkButtonStyle` (hover glow, press flash, bounce release) and
`CelShadedCard` (hover glow, neon border).

## Animation timing

0.15s attack · 0.4s settle · 0.6s bounce · 0.35s wipe · 0.12s glitch · 0.8s pulse
ring · 1.5s neon pulse · 0.05s stagger delay.

## Accessibility

All animations route through `AdaptiveAnimation`, which respects
`accessibilityReduceMotion` — continuous animations (pulse rings, scan lines,
breathing) stop completely when reduce-motion is enabled. The UI targets WCAG 2.1
AA (4.5:1 text, 3.0:1 UI) with VoiceOver labels on all interactive elements.
