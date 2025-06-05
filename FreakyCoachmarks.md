## FreakyCoachmark Class

A static utility class providing attached properties to configure coach marks on any view in .NET MAUI. Coach marks visually guide users through key UI elements.

### Attached Properties

#### AreCoachmarksEnabled (bool)
- **Description:** Enables or disables coach marks globally on a given `Page`.
- **Default:** `false`

#### ArrowStrokeWidth (float)
- **Description:** Width of the stroke used to draw the coach mark arrow.
- **Default:** `2.0f`

#### ArrowStyle (`ArrowStyle`)
- **Description:** The style used to draw the coach mark arrow (e.g., `Default`, `Curved`).
- **Default:** `ArrowStyle.Default`

#### ArrowColor (`Color`)
- **Description:** Color of the arrow pointing toward the target view.
- **Default:** `Colors.Red`

#### FocusAnimationColor (`Color`)
- **Description:** Color used for the focus animation around the highlighted area.
- **Default:** `Constants.focusAnimationColor`

#### HighlightPadding (float)
- **Description:** Padding between the highlighted view and the visual highlight shape.
- **Default:** `0.0f`

#### PreferredPosition (`CoachmarkPosition`)
- **Description:** Preferred position of the tooltip/overlay relative to the highlight view.
- **Default:** `CoachmarkPosition.Auto`

#### OverlayMargin (float)
- **Description:** Margin applied between the overlay and highlight view.
- **Default:** `10.0f`

#### HighlightShapeCornerRadius (float)
- **Description:** Corner radius for the highlight shape when using a rounded rectangle.
- **Default:** `10.0f`

#### CoachmarkAnimation (`CoachmarkAnimationStyle`)
- **Description:** The animation style that is applied to the coach mark.
- **Default:** `CoachmarkAnimationStyle.None`

#### HighlightShape (`HighlightShape`)
- **Description:** The shape of the highlight area.
- **Default:** `HighlightShape.RoundRectangle`

#### OverlayView (`IView`)
- **Description:** A custom view to render as the coach mark’s tooltip or overlay content.
- **Default:** `null`

#### DisplayOrder (`int`)
- **Description:** The display order for the coachmarks
- **Default:** `int.MaxValue`

#### OwningPage (`Page`)
- **Description:** The page where all the current coachmarks will be mapped to, THIS IS MANDATORY!
- **Default:** `null`

---

### Usage Example

```
<ContentPage
    xmlns:freaky="clr-namespace:Maui.FreakyUXKit;assembly=Maui.FreakyUXKit"
    x:Name="page"
    freaky:FreakyCoachmark.AreCoachmarksEnabled="True">

    <Button
        Text="Tap Me"
        freaky:FreakyCoachmark.HighlightShape="Circle"
        freaky:FreakyCoachmark.CoachmarkAnimation="Pulse"
        freaky:FreakyCoachmark.PreferredPosition="Top"
        freaky:FreakyCoachmark.HighlightPadding="8"
        freaky:FreakyCoachmark.OwningPage="{x:Reference page}"
        freaky:FreakyCoachmark.HighlightShapeCornerRadius="4" />

</ContentPage>
```
