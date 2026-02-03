# VALO Studios | Client Intake Form with AI Analysis

A single-file HTML web application for qualifying prospects before sales calls with intelligent lead scoring.

![VALO Studios](https://img.shields.io/badge/VALO-Studios-purple?style=for-the-badge)
![Version](https://img.shields.io/badge/version-1.0.0-cyan?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)

## 🎯 Purpose

Streamline the client intake process and automatically score leads based on their AI readiness, budget, timeline, and business needs. Perfect for agencies and consultancies looking to prioritize their sales pipeline.

## ✨ Features

### Multi-Step Intake Form
- **Company Information** - Name, size, industry, website
- **Current AI Usage** - Understand where they are in their AI journey
- **Biggest Challenges** - Select from common pain points or add custom
- **Goals for AI Integration** - Prioritized business outcomes
- **Budget & Timeline** - Qualify based on buying signals
- **Contact Details** - Complete lead capture

### AI Scoring Engine
- **Score Range**: 0-100 points
- **Scoring Factors**:
  - Budget (0-30 points)
  - Timeline urgency (0-25 points)
  - Company size (0-20 points)
  - Challenge clarity (0-15 points)
  - Goal specificity (0-10 points)

### Lead Categories
- 🔥 **Hot (80+)**: High priority, book call within 24h
- 🌡️ **Warm (50-79)**: Medium priority, nurture and qualify
- ❄️ **Cold (<50)**: Long-term nurturing required

### Output & Reporting
- Visual score with animated ring
- Category-based color coding
- Recommended next steps
- Summary report (copy/print)
- Lead data export (JSON)
- Local storage history

## 🚀 Usage

1. Open `index.html` in any modern browser
2. Complete the 6-step intake form
3. View AI-generated analysis and recommendations
4. Export lead data or copy report

No server required - runs entirely client-side with localStorage for data persistence.

## 🎨 Design

- **Theme**: Dark mode with VALO Studios branding
- **Colors**: Purple (#8b5cf6), Cyan (#06b6d4), Pink accents
- **Responsive**: Mobile-first design
- **Animations**: Smooth transitions and micro-interactions

## 📦 Dependencies

- [Tailwind CSS](https://tailwindcss.com/) (via CDN)
- [Lucide Icons](https://lucide.dev/) (via CDN)
- [Google Fonts](https://fonts.google.com/) - Inter & JetBrains Mono

## 🔒 Data Storage

All data is stored locally in the browser using `localStorage`:
- Lead history persists across sessions
- No data sent to external servers
- Export functionality for backup/migration

## 📄 License

MIT License - Built by VALO Studios

---

**VALO Studios** - Intelligence at the Speed of Light ⚡
