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