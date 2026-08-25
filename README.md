
# Flask Playground

A simple Flask web application that dynamically renders colored boxes on a web page using HTML, CSS, and Jinja2 templates.

## Features

- **Dynamic Box Generation:** Render a customizable number of colored boxes.
- **Custom Styling:** Control background colors for boxes dynamically via URL routing.
- **Responsive Layout:** Flexbox layout centered on the screen.

## Routes

- `/play` - Displays 3 default light blue boxes.
- `/play/<x>` - Displays `x` number of light blue boxes.
- `/play/<x>/<color>` - Displays `x` number of boxes with a specified custom `color` (e.g., `red`, `blue`, `#ff0000`).

## Tech Stack

- **Backend:** Python, Flask, Jinja2
- **Frontend:** HTML5, CSS3

