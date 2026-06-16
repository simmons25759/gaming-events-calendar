# Gaming Events Calendar 🎮

A beautiful, interactive calendar website that displays gaming events happening on Saturdays.

## Features

- 📅 **Interactive Calendar**: Navigate through months with previous/next buttons
- 🎮 **Gaming Events**: View all gaming events scheduled for Saturdays
- 🎯 **Highlighted Saturdays**: Saturday dates are visually highlighted
- 📍 **Event Indicators**: Visual indicators show which Saturdays have events
- 📋 **Upcoming Events List**: See all upcoming events sorted by date
- 📱 **Responsive Design**: Works great on desktop, tablet, and mobile devices

## Event Types

- **Esports**: Professional gaming tournaments
- **Conference**: Gaming industry conferences and expos
- **Community**: Local community gaming events

## Getting Started

1. Clone the repository:
```bash
git clone https://github.com/simmons25759/gaming-events-calendar.git
cd gaming-events-calendar
```

2. Open `index.html` in your web browser (or use a local server)

## File Structure

- `index.html` - Main HTML structure
- `styles.css` - Styling and responsive design
- `script.js` - Calendar logic and event management

## Adding Events

To add new gaming events, edit the `gamingEvents` array in `script.js`:

```javascript
{
    date: 'YYYY-MM-DD',
    title: 'Event Title',
    description: 'Event Description',
    type: 'esports' // or 'conference' or 'community'
}
```

Make sure the date is a Saturday!

## Customization

- Change colors in `styles.css`
- Modify the gradient background in the `body` selector
- Adjust the purple theme colors (`#667eea`, `#764ba2`)

## Future Enhancements

- Add event filtering by type
- Integration with a backend API
- User accounts to save favorite events
- Email notifications for upcoming events
- Add event creation form

## License

Feel free to use this project for your gaming events calendar!
