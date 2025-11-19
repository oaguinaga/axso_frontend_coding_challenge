# Contract Onboarding - Vue 3 Challenge

A modern Contract Onboarding page built with Vue 3, Composition API, and Vite. This project implements a responsive accordion-based interface for displaying contract details.

## 🚀 Features

- **Vue 3 Composition API**: Modern reactive component architecture
- **Reusable Accordion Component**: Accessible, keyboard-friendly, and animated
- **Responsive Design**: Optimized for desktop, tablet, and mobile devices
- **No UI Frameworks**: Pure HTML, CSS, and JavaScript implementation
- **Accessibility**: Semantic HTML with proper ARIA attributes
- **Smooth Animations**: CSS transitions for accordion expand/collapse

## 📋 Requirements

- Node.js (v16 or higher recommended)
- npm or yarn package manager

## 🛠️ Installation

Clone the repository and install dependencies:

```bash
npm install
```

## 🚀 Development

Start the development server with hot module replacement:

```bash
npm run dev
```

The application will be available at `http://localhost:5173` (default Vite port).

## 🏗️ Build

Create a production-ready build:

```bash
npm run build
```

The optimized files will be generated in the `dist/` directory.

## 👀 Preview Production Build

Preview the production build locally:

```bash
npm run preview
```

## 📁 Project Structure

```
axso_etrm_frontend_coding_challenge/
├── src/
│   ├── assets/
│   │   └── icons/
│   │       ├── logo.png
│   │       ├── flag-france.png
│   │       └── chevron-red.png
│   ├── components/
│   │   └── Accordion.vue
│   ├── App.vue
│   ├── main.js
│   └── style.css
├── index.html
├── vite.config.js
├── package.json
└── README.md
```

## 🎨 Design Specifications

### Typography

- **Page Title**: Lucida Console, 36px, font-weight 300
- **Section Title**: Lucida Console, 20px, font-weight 700
- **Accordion Title**: Lucida Console, 20px, font-weight 700
- **Labels**: Open Sans, 14px, font-weight 700
- **Values**: Open Sans, 14px, font-weight 400

### Colors

- Primary Text: `#1F1F1F`
- Secondary Text: `#3D3D3D`
- Surface: `#F8F8F8`
- Border: `#E0E0E0`
- Accent Red: `#D32F2F`

### Responsive Breakpoints

- **Desktop** (≥1200px): 2-column grid layout
- **Tablet** (768px - 1199px): Adaptive 2-column or 1-column layout
- **Mobile** (≤767px): Single column layout

## 🎯 Component Architecture

### Accordion Component

**Props:**
- `title` (String, required): The accordion header title

**Slots:**
- `default`: Content to display when accordion is expanded

**Features:**
- Click-to-toggle functionality
- Rotating chevron icon (180° rotation on expand)
- Smooth height transition animation
- Accessible button with `aria-expanded` attribute
- Keyboard navigation support

## 🔍 Key Implementation Details

### Text Overflow Handling

All value fields implement text truncation with native tooltips:

```css
white-space: nowrap;
overflow: hidden;
text-overflow: ellipsis;
```

Full values are displayed via the `title=""` attribute.

### Accordion Animation

The accordion uses CSS transitions for smooth expand/collapse:

```css
.accordion-content {
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.3s ease-in-out;
}

.accordion-content-expanded {
  max-height: 500px;
}
```

### Chevron Rotation

The chevron icon rotates 180° when the accordion expands:

```css
.chevron-icon {
  transition: transform 0.3s ease;
  transform: rotate(0deg);
}

.chevron-icon.chevron-expanded {
  transform: rotate(180deg);
}
```

## 🌐 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 📝 Tech Stack

- **Vue 3**: Progressive JavaScript framework
- **Vite**: Next-generation frontend build tool
- **Composition API**: Modern Vue 3 reactive composition
- **Pure CSS**: No preprocessing or UI frameworks

## 📄 License

This project is part of a coding challenge.

## 🤝 Contributing

This is a challenge project. No contributions are currently accepted.

---

Built with ❤️ using Vue 3 and Vite
