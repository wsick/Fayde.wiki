Fayde provides a high level of compatibility with Silverlight.  This document will ease transitions with incompabilities and adaptations.  

Fayde fully embraces MVVM.  There are a plethora of features supporting MVVM in a more elegant manner than Silverlight.  Keep this in mind when understanding the adaptations.

The following is a list of sections for this document:

- [UserControl](#UserControl)

## UserControl

`UserControl` is not supported.  We believe `UserControl` to be an anti-pattern.

### Workaround

Assess the reasons for building a `UserControl`.  

If your UserControl is domain-specific to provide view reusability, we have provided `ContentControl.ContentUri`.  This will load any XAML document assuming the root element is a `UIElement`.  DataContext will flow into your XAML document seamlessly.

```
# Main View
...
    <ContentControl ContentUri="path/to/document.fayde" />
...

# document.fayde
<Grid 
    xmlns="http://schemas.wsick.com/fayde"
    xmlns:x="http://schemas.wsick.com/fayde/x">
    ...
</Grid>
```


If your `UserControl` has code-behind to automate the UI, consider building a `Control`.  You will get elegant management that should **rarely** be domain-specific.  Learn [how to build a control](Create-a-control).