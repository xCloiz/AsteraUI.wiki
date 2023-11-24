# CustomBorder

A `ViewModifier` in SwiftUI that applies customizable borders to any view, allowing specific sides to be selected.

## BorderSide

An `OptionSet` that represents the sides where the border can be applied.

### Options

- `top`: Applies the border to the top side of the view.
- `bottom`: Applies the border to the bottom side.
- `leading`: Applies the border to the leading (left) side.
- `trailing`: Applies the border to the trailing (right) side.
- `all`: Applies the border to all sides.

## Parameters

- `color: Color` - Color of the border.
- `sides: BorderSide` - Specifies which sides of the view should display the border. Options are `.top`, `.bottom`, `.leading`, `.trailing`, and `.all`.
- `width: CGFloat` - Thickness of the border.

## Usage

```swift
AnyView()
    .customBorder(
        color: .black,    // Color of the border
        sides: .all,      // Sides to apply the border
        width: 1          // Width of the border
    )
```

# InlineValidator

A `ViewModifier` in SwiftUI that applies a colored border to a view based on validation conditions. It allows customization of border sides.

## Parameters

- `isValid: Bool?` - An optional Boolean to determine the validation state. Shows `validColor` when `true`, `invalidColor` when `false`, and `idleColor` when `nil`.
- `validColor: Color` - Color of the border for a valid state.
- `invalidColor: Color` - Color of the border for an invalid state.
- `idleColor: Color` - Border color for an undetermined state (`nil`).
- `width: CGFloat` - Thickness of the border.
- `borderSides: BorderSide` - Specifies which sides of the view should display the border.

## Usage

```swift
AnyView()
    .inlineValidator(
        isValid: validationCondition,
        validColor: .green, 
        invalidColor: .red, 
        idleColor: .clear, 
        width: 1,
        borderSides: .all
    )