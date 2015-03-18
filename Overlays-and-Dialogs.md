Overlays and Dialogs were introduced in v0.16.20.  Dialogs work slightly different in Fayde than ChildWindow in Silverlight.  This difference emerged from a technical constraint, but we believe this to be a better pattern for showing overlay visuals and dialogs.  This document begins with [Overlay](#overlay) and finishes with [Dialog](#dialog).

## Overlay

```typescript
namespace Fayde.Controls.Primitives {
    class Overlay extends FrameworkElement {
        static VisualProperty: DependencyProperty;
        static VisualUriProperty: DependencyProperty;
        static VisualViewModelProperty: DependencyProperty;
        static IsOpenProperty: DependencyProperty;
        static MaskBrushProperty: DependencyProperty;
        static ClosedCommandProperty: DependencyProperty;

        Visual: UIElement;
        VisualUri: Uri;
        VisualViewModel: any;
        IsOpen: boolean;
        MaskBrush: Media.Brush;
        ClosedCommand: Input.ICommand;
    
        Opened: nullstone.Event<nullstone.IEventArgs>;
        Closed: nullstone.Event<OverlayClosedEventArgs>;
    }
}
```

To use, place an `Overlay` in the XAML next to the trigger.  The `Visual` is transposed into a new layer that is displayed when `IsOpen` is `true`.  The `MaskBrush` describes the display of a background element on the new layer.  If the `MaskBrush` is set to any brush other than `{x:Null}` (XAML) or `null` (code), then all mouse/touch events will be captured.  If the background element is clicked, the overlay will be closed.

#### TestSite example
- Main View - [Overlay/basic.fap](https://github.com/wsick/Fayde/blob/master/testsite/Overlay/basic.fap).

The following bindings are set by default for use with MVVM:
 - `VisualViewModel` --> `{Binding Path=OverlayDataContext}`
 - `IsOpen` --> `{Binding IsOpen, Mode=TwoWay}`
 - `ClosedCommand` --> `{Binding ClosedCommand}`

To take advantage of this automation, data-bind the `DataContext` of the overlay to a `DialogViewModel`.

#### TestSite example
- Main View - [Overlay/dialog.fap](https://github.com/wsick/Fayde/blob/master/testsite/Overlay/dialog.fap)
- Main View Model - [Overlay/MainDialogViewModel.ts](https://github.com/wsick/Fayde/blob/master/testsite/Overlay/MainDialogViewModel.ts)

## Dialog

Dialog is a ContentControl contained within an overlay visual.