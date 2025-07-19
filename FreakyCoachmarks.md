## FreakyCoachmark Class

A static utility class providing attached properties to manage and customise coachmarks on views in .NET MAUI applications.

NOTE: Certain properties will only work when not associated with the right CoachmarkAnimationStyle

### Attached Properties

#### ArrowStrokeWidth (float)
- **Description:** Defines the stroke width of the arrow pointing at the highlighted view.
- **Default:** 2.0

#### ArrowStyle (ArrowStyle)
- **Description:** Specifies the style of the arrow (e.g., Default, Curved).
- **Default:** ArrowStyle.Default

#### ArrowColor (Color)
- **Description:** Defines the color of the arrow drawn in the coachmark.
- **Default:** Colors.Red

#### FocusAnimationColor (Color)
- **Description:** Sets the color of the pulsing animation around the highlighted area.
- **Default:** Constants.focusAnimationColor

#### HighlightPadding (float)
- **Description:** Additional space around the highlighted view.
- **Default:** 0.0

#### PreferredPosition (CoachmarkPosition)
- **Description:** Determines the preferred position of the coachmark tooltip relative to the view (e.g., Top, Bottom).
- **Default:** CoachmarkPosition.Auto

#### OverlayMargin (float)
- **Description:** Sets the margin around the overlay.
- **Default:** 10.0

#### HighlightShapeCornerRadius (float)
- **Description:** Corner radius when using a rounded rectangle highlight shape.
- **Default:** 10.0

#### CoachmarkAnimation (CoachmarkAnimationStyle)
- **Description:** Type of animation applied to the coachmark (e.g., Spotlight, Pulse).
- **Default:** CoachmarkAnimationStyle.Spotlight

#### HighlightShape (HighlightShape)
- **Description:** Defines the shape of the highlight (Circle, Rectangle, RoundRectangle).
- **Default:** HighlightShape.RoundRectangle

#### OverlayView (IView)
- **Description:** Custom view rendered as an overlay within the coachmark.
- **Default:** null

#### AreCoachmarksEnabled (bool)
- **Description:** Enables or disables coachmarks on a page.
- **Default:** false

#### DisplayOrder (int)
- **Description:** Determines the display order of multiple coachmarks on the same page.
- **Default:** int.MaxValue

#### OwningPage (Page)
- **Description:** The page associated with the view, helping the system track coachmark ownership.
- **Default:** null

---


### Remarks

- All properties are attached properties and can be used directly in XAML.
- The coachmarks are displayed automatically when the page is loaded if `AreCoachmarksEnabled` is set to true.
- Use `DisplayOrder` to control sequencing when multiple coachmarks are displayed on a page.

---

### Example Usage (XAML)

```xml
<Button
    Text="Next"
    freaky:FreakyCoachmark.HighlightShape="Circle"
    freaky:FreakyCoachmark.CoachmarkAnimation="Pulse"
    freaky:FreakyCoachmark.DisplayOrder="1"/>
