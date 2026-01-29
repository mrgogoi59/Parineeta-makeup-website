# Parineeta - Professional Makeup Artist Website

A luxury, elegant website for professional makeup artist Parineeta based in Jorhat, Assam, India.

## Features

- 🎨 Beautiful, responsive design with luxury aesthetic
- 📱 Mobile-first approach
- 🎯 Multiple pages: Home, About, Services, Portfolio, Courses, Availability, Booking
- 💬 WhatsApp integration
- 📅 Availability checker with calendar
- 🖼️ Instagram-style gallery
- ⭐ Client testimonials

## Tech Stack

- Next.js 14
- React 18
- TypeScript
- Tailwind CSS
- Framer Motion (animations)

## Getting Started

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Start production server
npm start
```

Open [http://localhost:3000](http://localhost:3000) to view the website.

## Project Structure

```
├── app/                    # Next.js app directory
│   ├── page.tsx           # Home page
│   ├── about/             # About page
│   ├── services/          # Services page
│   ├── portfolio/         # Portfolio/Gallery page
│   ├── courses/           # Courses page
│   ├── availability/       # Availability checker page
│   ├── booking/           # Booking/Contact page
│   ├── layout.tsx         # Root layout
│   └── globals.css        # Global styles
├── components/            # Reusable components
│   ├── Header.tsx        # Navigation header
│   ├── Footer.tsx        # Footer component
│   ├── FloatingWhatsApp.tsx  # WhatsApp button
│   ├── ServiceCard.tsx   # Service card component
│   ├── CourseCard.tsx    # Course card component
│   └── TestimonialCard.tsx  # Testimonial card
├── lib/                  # Utilities and data
│   └── data.ts           # Mock data (services, courses, testimonials, etc.)
└── public/               # Static assets
```

## Pages Overview

1. **Home** (`/`) - Hero section, services preview, gallery preview, testimonials, CTA
2. **About** (`/about`) - Professional introduction, philosophy, stats, location info
3. **Services** (`/services`) - All makeup services with cards, pricing, and booking links
4. **Portfolio** (`/portfolio`) - Filterable gallery with lightbox view
5. **Courses** (`/courses`) - Makeup courses with details and enrollment
6. **Availability** (`/availability`) - Calendar-based availability checker
7. **Booking** (`/booking`) - Contact form, Google Maps, social links

## Customization

### Update Contact Information
Edit `lib/data.ts` to update:
- Phone number
- Email address
- Social media links
- Location/address
- Google Maps embed URL

### Update Content
- Services: Edit `services` array in `lib/data.ts`
- Courses: Edit `courses` array in `lib/data.ts`
- Portfolio: Edit `portfolioImages` array in `lib/data.ts`
- Testimonials: Edit `testimonials` array in `lib/data.ts`

### Styling
- Colors: Edit `tailwind.config.ts` for custom color palette
- Fonts: Update Google Fonts import in `app/globals.css`

## Notes

- Images are currently using Unsplash placeholders - replace with actual images
- Availability checker uses mock data - integrate with backend for real availability
- Booking form is frontend-only - connect to backend/email service for submissions
- WhatsApp link needs to be updated with actual phone number
- Google Maps embed URL needs to be updated with actual location coordinates
