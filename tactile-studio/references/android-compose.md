# Tactile Studio — Android (Jetpack Compose) Implementation Guide

## 1. Semantic Palette (`TactilePalette`)
Provide a `CompositionLocal` (`LocalTactilePalette`) with Light (`#FAF8F4` bg, `#F1EDE4` rail, `#F5F1E8` surface, `#FFFFFF` card, `#1C1917` text, `#6B645C` muted, `#E1DBD0` border, `#CBC3B5` ledge) and Dark (`#12151F` bg, `#171B27` rail, `#1B2030` surface, `#22283A` card, `#F3F1EC` text, `#9AA3BA` muted, `#303750` border, `#10131E` ledge) values matching `SKILL.md`.

## 2. 3D Keycap Button Composable
```kotlin
@Composable
fun TactileKeycapButton(
    onClick: () -> Unit,
    modifier: Modifier = Modifier,
    faceColor: Color = LocalTactilePalette.current.cardBg,
    borderColor: Color = LocalTactilePalette.current.border,
    ledgeColor: Color = LocalTactilePalette.current.ledge,
    contentColor: Color = LocalTactilePalette.current.text,
    cornerRadius: Dp = 14.dp,
    ledgeHeight: Dp = 4.dp,
    enabled: Boolean = true,
    content: @Composable RowScope.() -> Unit,
) {
    val interactionSource = remember { MutableInteractionSource() }
    val isPressed by interactionSource.collectIsPressedAsState()
    val haptic = LocalHapticFeedback.current
    val shape = RoundedCornerShape(cornerRadius)

    val pressOffset by animateDpAsState(
        targetValue = when {
            !enabled -> 2.dp
            isPressed -> ledgeHeight - 1.dp
            else -> 0.dp
        },
        animationSpec = tween(durationMillis = 80, easing = FastOutSlowInEasing),
        label = "keycapOffset"
    )

    Box(
        modifier = modifier
            .padding(bottom = ledgeHeight)
            .clickable(
                interactionSource = interactionSource,
                indication = null,
                enabled = enabled,
                onClick = {
                    haptic.performHapticFeedback(HapticFeedbackType.TextHandleMove)
                    onClick()
                }
            )
    ) {
        // Hard zero-blur bottom ledge
        if (enabled) {
            Box(
                Modifier
                    .matchParentSize()
                    .offset(y = ledgeHeight)
                    .background(ledgeColor, shape)
            )
        }
        // Keycap face + 2dp border
        Row(
            modifier = Modifier
                .offset(y = pressOffset)
                .background(if (enabled) faceColor else LocalTactilePalette.current.border, shape)
                .border(2.dp, if (enabled) borderColor else LocalTactilePalette.current.border, shape)
                .padding(horizontal = 18.dp, vertical = 11.dp),
            verticalAlignment = Alignment.CenterVertically,
            horizontalArrangement = Arrangement.spacedBy(8.dp),
        ) {
            CompositionLocalProvider(LocalContentColor provides contentColor) {
                content()
            }
        }
    }
}
```

## 3. Tactile Card & Progress Bar
- **Card**: `Box` with a `4.dp` offset `border`-colored backing `RoundedCornerShape(18.dp)`, topped by a `cardBg` surface with `2.dp` border.
- **Progress Bar**: `16.dp` height `CircleShape` track in `palette.border`, animated fill width via `spring(dampingRatio = 0.65f, stiffness = Spring.StiffnessMediumLow)`, and a `4.dp` top specular highlight bar in `Color.White.copy(alpha = 0.34f)`.
- **No Material Elevation Blurs**: Always set `shadowElevation = 0.dp` on `Surface` / `Card`; depth comes strictly from hard bottom ledges and `2.dp` borders.
