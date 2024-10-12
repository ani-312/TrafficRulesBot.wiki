# Traffic Rules Bot

## Overview
This project is a simple web application that provides information about traffic rules. Users can select different categories to learn about various rules related to driving and road safety.

## Project Structure
The project consists of three main files:
- `index.html`: The HTML structure of the webpage.
- `styles.css`: The CSS styles for the webpage.
- `script.js`: The JavaScript logic to handle user interactions.

## Code

### HTML Code (`index.html`)

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Traffic Rules Bot</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <div class="container">
        <h1>Traffic Rules Bot</h1>
        <p>Ask about traffic rules by selecting a category:</p>
        <div class="categories">
            <button onclick="showRules('general')">General Rules</button>
            <button onclick="showRules('traffic_signals')">Traffic Signals</button>
            <button onclick="showRules('road_signs')">Road Signs</button>
            <button onclick="showRules('right_of_way')">Right of Way</button>
            <button onclick="showRules('speed_limits')">Speed Limits</button>
            <button onclick="showRules('parking')">Parking Rules</button>
            <button onclick="showRules('special')">Special Rules</button>
        </div>
        <div id="rules" class="rules"></div>
    </div>

    <script src="script.js"></script>
</body>
</html>
