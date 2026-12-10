# Tactile Studio — iOS (SwiftUI) Implementation Guide

## 1. Semantic Palette (`TactilePalette`)
Define adaptive `Color` assets (Light / Dark) matching the canonical hex values in `SKILL.md`:
- `bg`: `#FAF8F4` / `#12151F`
- `sidebarBg`: `#F1EDE4` / `#171B27`
- `surface`: `#F5F1E8` / `#1B2030`
- `cardBg`: `#FFFFFF` / `#22283A`
- `text`: `#1C1917` / `#F3F1EC`
- `muted`: `#6B645C` / `#9AA3BA`
- `border`: `#E1DBD0` / `#303750`
- `ledge`: `#CBC3B5` / `#10131E`
- `accent` / `accentLedge`: `#4F46E5` / `#3730A3` (Dark: `#818CF8` / `#4F46E5`)
- `success` / `successLedge`: `#0D9488` / `#0F766E` (Dark: `#14B8A6` / `#0F766E`)
- `warn` / `warnLedge`: `#EA580C` / `#C2410C` (Dark: `#FB923C` / `#C2410C`)
- `danger` / `dangerLedge`: `#E11D48` / `#BE123C` (Dark: `#FB7185` / `#BE123C`)

## 2. 3D Keycap `ButtonStyle`
```swift
import SwiftUI

struct TactileKeycapButtonStyle: ButtonStyle {
    var face: Color = .tactileCardBg
    var border: Color = .tactileBorder
    var ledge: Color = .tactileLedge
    var foreground: Color = .tactileText
    var cornerRadius: CGFloat = 14
    var ledgeHeight: CGFloat = 4

    func makeBody(configuration: Configuration) -> some View {
        let depressed = configuration.isPressed
        let yOffset: CGFloat = depressed ? (ledgeHeight - 1) : 0

        configuration.label
            .font(.system(size: 14, weight: .heavy, design: .default))
            .foregroundStyle(foreground)
            .padding(.horizontal, 18)
            .padding(.vertical, 11)
            .background(
                ZStack {
                    // Hard zero-blur bottom ledge
                    RoundedRectangle(cornerRadius: cornerRadius, style: .continuous)
                        .fill(ledge)
                        .offset(y: ledgeHeight)
                    // Keycap face + 2pt border
                    RoundedRectangle(cornerRadius: cornerRadius, style: .continuous)
                        .fill(face)
                        .overlay(
                            RoundedRectangle(cornerRadius: cornerRadius, style: .continuous)
                                .stroke(border, lineWidth: 2)
                        )
                        .offset(y: yOffset)
                }
            )
            .offset(y: 0) // layout frame stays stable
            .padding(.bottom, ledgeHeight)
            .animation(.easeOut(duration: 0.08), value: depressed)
            .onChange(of: depressed) { _, isDown in
                if isDown {
                    UIImpactFeedbackGenerator(style: .light).impactOccurred()
                }
            }
    }
}
```

## 3. Tactile Card Modifier
```swift
struct TactileCardModifier: ViewModifier {
    var topAccent: Color? = nil

    func body(content: Content) -> some View {
        content
            .padding(20)
            .background(
                ZStack {
                    RoundedRectangle(cornerRadius: 18, style: .continuous)
                        .fill(Color.tactileBorder)
                        .offset(y: 4)
                    RoundedRectangle(cornerRadius: 18, style: .continuous)
                        .fill(Color.tactileCardBg)
                        .overlay(
                            RoundedRectangle(cornerRadius: 18, style: .continuous)
                                .stroke(Color.tactileBorder, lineWidth: 2)
                        )
                }
            )
            .padding(.bottom, 4)
    }
}
```

## 4. Motion & Typography Conventions
- Use `.fontWeight(.heavy)` or `.bold` for titles, buttons, and pills; `.tracking(0.8)` + `.textCase(.uppercase)` + `11pt` for kickers.
- Use `.spring(response: 0.30, dampingFraction: 0.66)` for spring pops and progress bar fills.
- Respect `@Environment(\.accessibilityReduceMotion)`.
