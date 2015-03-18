Overlays and Dialogs were introduced in v0.16.20.  Dialogs work slightly different in Fayde than ChildWindow in Silverlight.  This difference emerged from a technical constraint, but we believe this to be a better pattern for showing overlay visuals and dialogs.  This document begins with [Overlay](#overlay) and finishes with [Dialog](#dialog).

## Overlay

```typescript
class Overlay extends FrameworkElement {
    static VisualProperty: DependencyProperty;
    static IsOpenProperty: DependencyProperty;
    static MaskBrushProperty: DependencyProperty;

    Visual: UIElement;
    IsOpen: boolean;
    MaskBrush: Media.Brush;
    
    Opened: nullstone.Event<nullstone.IEventArgs>;
    Closed: nullstone.Event<nullstone.IEventArgs>;
}
```

To use, place an `Overlay` in the XAML next to the trigger.  The `Visual` is transposed into a new layer that is displayed when `IsOpen` is `true`.  The `MaskBrush` describes the display of a background element on the new layer.  If the `MaskBrush` is set to any brush other than `{x:Null}` (XAML) or `null` (code), then all mouse/touch events will be captured.  If the background element is clicked, the overlay will be closed.

See testsite example @ [Overlay/basic.fap](https://github.com/wsick/Fayde/blob/master/testsite/Overlay/basic.fap)

## Dialog

Dialog is a ContentControl contained within an overlay visual.