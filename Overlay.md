
### `Tooltip`
Creates a tooltip that appears when hovering over a widget.
```python
from nevu_ui import Tooltip, TooltipType

# Create a tooltip
my_tooltip = Tooltip(type=TooltipType.Medium(title="Attention!", content="This is a very important button."))

# Bind to a widget
my_button = Button(..., tooltip=my_tooltip)
```

### `overlay` (OverlayManager)
Global manager for rendering on top of all menus.
* `overlay.add_element(name, surface, coordinates, layer)` — add a custom texture.
* `overlay.remove_element(name)` — remove an element.
