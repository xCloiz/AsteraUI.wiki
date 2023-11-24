# CustomBorder

A `ViewModifier` in SwiftUI that applies customizable borders to any view, allowing specific sides to be selected.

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
        isValid: validationCondition, // Replace with a Boolean condition to determine validity
        validColor: .green,           // Border color when content is valid (true)
        invalidColor: .red,           // Border color when content is invalid (false)
        idleColor: .clear,            // Border color when validation state is undetermined (nil)
        width: 1,                     // Width of the border
        borderSides: .all             // Sides of the view to apply the border. .all applies to all sides
    )
```