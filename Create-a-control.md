This guide should help developers understand the role and inner workings of controls.  Complain to us if it doesn't!

## Purpose
Why would a developer build a control?  In other frameworks, the concept of controls has been used a way to reuse code or change the look and feel of an existing control.  This is highly discourage as this can be accomplished other ways.  To better fit a UX plan, use styles and templates to theme the control.  Also, a control should not have business logic.  This is better accomplished using the MVVM pattern.

## Control Responsibilities
* Templating
 * Template
 * Background
 * Foreground
 * BorderBrush
 * BorderThickness
 * FontSize
 * FontFamily
 * FontStretch
 * FontStyle
 * FontWeight
 * Horizontal Alignment
 * Vertical Alignment
 * Padding
* Extended User Interaction
 * IsFocused
 * IsEnabled
 * IsTabStop
 * TabIndex
 * TabNavigation

## Getting started
A control is usually composed of 2 pieces: view and code.  Even if the control is a composition of other elements, the view still contains a template.  For this guide, I will assume that a [controls library](Create a controls library) has been created.  The view resides in the theme file as an implicit style and the code resides in a Typescript file labelled with the controls' namesake.

Library: ControlsLibrary, Control: Widget
#### Default.theme.xml
```
<ResourceDictionary
    xmlns="http://schemas.wsick.com/fayde"
    xmlns:x="http://schemas.wsick.com/fayde/x"
    xmlns:controls="lib:ControlsLibrary">
    <Style TargetType="controls:Widget">
        <Setter Property="Template">
            <Setter.Value>
                <ControlTemplate TargetType="controls:Widget">
                    <!-- Insert template -->
                </ControlTemplate>
            </Setter.Value>
        </Setter>
    </Style>
    <!-- Other styles... -->
</ResourceDictionary>
```
#### Widget.ts
```
module ControlsLibrary {
    import Control = Fayde.Controls.Control;
    export class Widget extends Control {
        //code...
    }
}
```

## Visual States
## Template Parts