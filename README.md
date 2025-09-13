# Discord Timestamp Generator

A sleek, user-friendly web tool for generating Discord's dynamic timestamp markers. Create time-based references that display differently for users in their local timezones.

## Features

- 🕒 Generate all Discord timestamp formats (short/long time, short/long date, relative)
- 📱 Responsive design that works on desktop and mobile devices
- 👀 Real-time preview of how timestamps will appear
- 📋 One-click copy functionality
- 🎨 Discord-themed dark mode interface
- ⚡ Instant conversion to Unix timestamp

## How to Use

1. Select a date using the date picker
2. Choose a time using the time selector
3. Pick your preferred format from the dropdown menu
4. Copy the generated code using the "Copy Code" button
5. Paste the code directly into any Discord message

## Timestamp Formats

| Format | Code | Example Output |
|--------|------|----------------|
| Short Time | `t` | 2:30 PM |
| Long Time | `T` | 2:30:45 PM |
| Short Date | `d` | 30/06/2023 |
| Long Date | `D` | June 30, 2023 |
| Short Date/Time | `f` | June 30, 2023 2:30 PM |
| Long Date/Time | `F` | Friday, June 30, 2023 2:30 PM |
| Relative Time | `R` | in 2 hours |

## Installation

No installation required! Simply open the `index.html` file in any modern web browser.

## Technical Details

This tool is built with:
- HTML5
- CSS3 with CSS variables for theming
- Vanilla JavaScript (no dependencies)
- Discord's timestamp syntax: `<t:UNIX_TIMESTAMP:FORMAT>`

The converter calculates Unix timestamps from user input and generates the appropriate Discord markup code.

## Contributing

Contributions are welcome! Feel free to:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## Support

If you encounter any issues or have questions:
1. Check the examples section for usage guidance
2. Ensure you've selected both date and time values
3. Verify your browser supports modern JavaScript features

For persistent issues, please open a GitHub issue with details about the problem.

---

**Note**: This tool is not officially affiliated with Discord Inc.
