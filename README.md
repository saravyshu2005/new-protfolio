# Portfolio Website

A clean and responsive portfolio website built with HTML, CSS, and JavaScript.

## Features

- **Home Section**: Name, role, and short introduction
- **About Me**: Personal background and interests
- **Skills**: Technical skills organized by category
- **Projects**: Showcase of work with descriptions and links
- **Contact**: Contact information and form
- **Responsive Design**: Works on all device sizes
- **Smooth Animations**: Scroll-based animations and hover effects

## Getting Started

### Option 1: Simple HTTP Server (Node.js)

1. Make sure you have Node.js installed
2. Run the server:
   ```bash
   node server.js
   ```
3. Open your browser and go to `http://localhost:3000`

### Option 2: Live Server (VS Code Extension)

1. Install the "Live Server" extension in VS Code
2. Right-click on `index.html` and select "Open with Live Server"

### Option 3: Python HTTP Server

```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

## Customization

### Personal Information
Edit the following in `index.html`:
- Name in the hero section
- Role/title
- About me text
- Contact information
- Project details

### Styling
Modify `styles.css` to change:
- Colors (update CSS variables)
- Fonts
- Layout
- Animations

### Skills & Projects
Update the skills and projects sections in `index.html` with your own:
- Technical skills
- Project descriptions
- Project links
- Technologies used

## File Structure

```
portfolio-website/
├── index.html          # Main HTML file
├── styles.css          # CSS styles
├── script.js           # JavaScript functionality
├── server.js           # Node.js server
├── package.json        # Project configuration
└── README.md           # This file
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## License

MIT License - feel free to use this template for your own portfolio!