
## 🎨 Customization Guide

### Change Colors
The site uses Tailwind's utility classes. Main color scheme:
- Primary: `amber-700`, `amber-800` (buttons, accents)
- Backgrounds: `stone-50`, `white`
- Text: `stone-800`, `stone-600`

To change the theme, replace color names in classes (e.g., change `amber-700` to `blue-700`)

### Update Room Information
Find the rooms section (around line 70) and modify:
- Room names
- Descriptions
- Prices (€79, €129, €199)
- Icons (🛏️, 🛋️, 🛁)

### Contact Details
Update footer information (around line 190):
- Hotel name
- Address
- Phone number
- Email

### Booking Form
The form currently shows a demo alert. To make it functional, you'll need to:
1. Replace `onsubmit` with your form handler
2. Update the `action` attribute
3. Add backend processing

## 📱 Responsive Breakpoints

- **Mobile**: Stacked layout, full-width elements
- **Tablet** (`md:`): 2-column layouts begin
- **Desktop**: 3-column room grid, expanded navigation

## 🧩 Key Components

| Section | Description |
|---------|-------------|
| Header | Logo, navigation, booking CTA |
| Hero | Welcome message and call-to-action |
| Rooms | 3-card room showcase with pricing |
| Booking Form | Date pickers, guest selection, extras |
| Amenities | 4-icon feature highlights |
| Footer | Contact info, links, policies |

## 🔧 Dependencies

- [Tailwind CSS CDN](https://cdn.tailwindcss.com) - loaded via script tag
- No JavaScript frameworks required
- No external images (uses emoji icons)

## 📝 License

Free to use for personal and commercial projects. Attribution appreciated but not required.

## 💡 Tips

- Replace emoji icons (🌊, 🏨, 🛏️) with actual images for production
- Add real form handling (currently shows demo alert)
- Consider adding a real booking engine integration
- Update the demo total calculation with actual pricing logic

## 🎯 Demo

The site includes a sample booking flow:
1. Browse rooms
2. Select dates (pre-filled with sample dates)
3. Choose rooms and guests
4. Add extras (parking, breakfast)
5. Click "book now" to see demo alert

---

**Made with 🏖️ for simple hotel websites**