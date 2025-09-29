# ⌚ Modern Analog Clock

A stylish, real-time analog clock built using pure HTML, CSS, and JavaScript. The design features a modern, dark theme with a **Neumorphism-inspired** aesthetic.

## ✨ Features

* **Real-Time Accuracy:** Displays the current time with second-by-second updates.
* **Smooth Motion:** Uses CSS transitions and JavaScript to create a fluid, continuous movement for all three hands.
* **Modern Design:** Dark mode theme with a circular layout, high-contrast numbers, and a vibrant second hand.
* **Pure Stack:** Built with no external libraries or frameworks (Vanilla JS, HTML, CSS).

## 🚀 Getting Started

This project is a single-file application. To run it, simply follow these steps.

1.  **Save the Code:** Copy the entire block of HTML, CSS, and JavaScript into a single file named `index.html`.
2.  **Open in Browser:** Double-click the `index.html` file, or right-click and choose "Open with..." your preferred web browser (Chrome, Firefox, Safari, etc.).

The clock will automatically start and display the current time based on your computer's system clock.

## 🛠️ Technology Stack

| Technology | Purpose |
| :--- | :--- |
| **HTML5** | Structure for the clock face, numbers, and hands. |
| **CSS3** | Styling, dark theme, Neumorphism shadow effects, hand dimensions, and initial positioning. Uses **CSS Variables** (`--n`, `--rotate`) for dynamic styling. |
| **JavaScript (ES6)** | Handles the clock's core logic: fetching the current time, calculating the rotation angle for each hand, and updating the CSS variables every second. |

## ⚙️ How the Rotation Works

The core of the functionality is in the JavaScript `clockTick` function, which converts time values into degrees of rotation:

1.  **Time Normalization:** The current time (seconds, minutes, and hours) is normalized to a value between **0 and 1**. This includes a carry-over effect (e.g., the minute hand position is influenced by the current second).

    * `const seconds = date.getSeconds() / 60;`
    * `const minutes = (seconds + date.getMinutes()) / 60;`
    * `const hours = (minutes + date.getHours()) / 12;`

2.  **Angle Calculation:** The normalized value is multiplied by **360** (the total degrees in a circle) to get the final rotation angle.

    * `rotation * 360`

3.  **CSS Application:** The calculated angle is applied to the hands using a CSS variable (`--rotate`), which is then used in a `transform: rotate(...)` property.

    * `element.style.setProperty('--rotate', rotation * 360);`

This process is repeated every **1000 milliseconds** (`setInterval(clockTick, 1000);`).

## 🎨 Styling Highlights

The CSS employs a modern dark aesthetic with a focus on depth and contrast:

* **Neumorphism:** The `.clock` container uses a combination of `box-shadow` (inner and outer) to create a soft, embossed look against the dark background (`#1a1a1a`).
* **Hand Styling:** The hands are differentiated by color (`#e0e0e0` for hour, `#b3d9ff` for minute, `#ff5722` for second) and width.
* **Second Hand Shape:** The `.second-hand` uses a `clip-path` property to give it an elegant, pointed tip, distinguishing it from the simple rounded shapes of the other hands.

---

Feel free to fork this repository and modify the styles to create your own unique clock!
