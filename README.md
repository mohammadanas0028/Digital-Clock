# Digital-Clock
🕒 Modern Digital Clock built with HTML, CSS &amp; JavaScript, featuring a real-time clock, dynamic date/day display, AM/PM indicator, and a stylish glassmorphism UI with a scenic background.

## Features

- Displays current hours and minutes.
- Displays seconds with AM/PM format.
- Displays the current date and month.
- Displays the current year.
- Displays the current day.
- Responsive design for different screen sizes.
- Mobile and tablet friendly layout.
- Prevents clock elements from overflowing outside the container.
- Automatically adjusts font sizes according to screen width.
- Uses CSS Grid and Flexbox for responsive positioning.

## Technologies Used

- HTML5
- CSS3
- JavaScript

## Responsive Design

The website was made responsive using CSS media queries.

### Desktop

The original desktop layout is maintained for larger screens.

### Tablet

For screens up to `768px`, the clock layout is adjusted to fit properly within the available screen width.

Changes include:

- Reduced clock font sizes.
- Adjusted container width.
- Converted the information section into a responsive CSS Grid.
- Removed fixed positioning from clock elements.
- Prevented elements from going outside the container.

### Mobile

For screens up to `480px`, the layout is further optimized.

Changes include:

- Smaller and responsive font sizes.
- Reduced spacing between elements.
- Responsive container width.
- Two-column layout for year, day, AM/PM, and seconds.
- Date is displayed across the full width.
- Improved alignment and spacing.

### Small Mobile Devices

For screens up to `360px`, additional adjustments were added to make the clock fit on smaller devices.

## CSS Improvements

The responsive design uses:

- `@media` queries
- `display: flex`
- `display: grid`
- `grid-template-columns`
- `clamp()`
- `position: static`
- Responsive widths and spacing

The `clamp()` function is used to dynamically adjust the clock font size according to the screen width.
