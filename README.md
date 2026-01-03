# Interactive Calculator Frontend

A highly interactive, modern calculator with animations, sound effects, theme switching, and calculation history.

## Features

### Core Functionality
- **Basic Operations**: Addition, subtraction, multiplication, and division
- **Advanced Display**: Shows current expression and result separately
- **Error Handling**: Division by zero protection with error display

### Interactive Elements
- **Animations**: Button press animations, hover effects, and display glow
- **Sound Effects**: Different tones for numbers, operators, calculations, and errors
- **Theme Switching**: Toggle between dark and light themes
- **Calculation History**: View and reuse previous calculations (last 10)
- **Keyboard Support**: Full keyboard navigation with visual feedback

### Visual Enhancements
- **Smooth Transitions**: All interactions have smooth CSS transitions
- **Hover Effects**: Buttons lift and glow on hover
- **Active States**: Visual feedback when buttons are pressed
- **Responsive Design**: Works on all screen sizes
- **Modern UI**: Clean, professional design with proper spacing

## How to Use

1. Open `index.html` in your web browser
2. Use the on-screen buttons or keyboard for calculations
3. Click the 📜 icon to view calculation history
4. Click the 🌙 icon to toggle between dark/light themes
5. Click any history item to reuse that result

### Keyboard Shortcuts

- **Numbers**: 0-9
- **Operations**: +, -, *, /
- **Equals**: Enter or =
- **Clear**: Escape or C
- **Backspace**: Backspace key
- **Decimal**: . (period)
- **History**: H key
- **Theme Toggle**: T key

## Interactive Features

### Sound System
- Different audio tones for each action type
- Uses Web Audio API for dynamic sound generation
- Subtle volume levels for pleasant user experience

### Animation System
- Button press animations with scale effects
- Display glow effect on value changes
- Fade-in animations for history items
- Smooth theme transitions

### History System
- Automatically stores last 10 calculations
- Clickable history items for instant result reuse
- Scrollable history panel
- Clear visual hierarchy

### Theme System
- Dark theme: Professional gray color scheme
- Light theme: Clean white with gradient background
- Smooth transitions between themes
- Persistent visual consistency

## Technologies Used

- **HTML5**: Semantic markup and modern features
- **Tailwind CSS**: Utility-first CSS framework (via CDN)
- **Vanilla JavaScript**: All interactivity and logic
- **Web Audio API**: Dynamic sound generation
- **CSS Animations**: Smooth transitions and effects

## File Structure

```
calculator/
├── index.html          # Complete calculator application
└── README.md           # This documentation
```

## Browser Support

This calculator works in all modern browsers including:
- Chrome (recommended)
- Firefox
- Safari
- Edge

**Note**: Sound effects require Web Audio API support, available in all modern browsers.

## Performance

- Lightweight single-file implementation
- Optimized animations using CSS transforms
- Efficient event handling
- Minimal memory footprint with history limit
