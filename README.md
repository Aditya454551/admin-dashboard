Admin Dashboard / Analytics Dashboard

A responsive admin and analytics dashboard for a fictional coffee-subscription business, built to practice enterprise UI/UX: reusable components, consistent spacing and typography, and a clear visual hierarchy.


<img width="1887" height="886" alt="Screenshot 2026-12-20 094907" src="https://github.com/user-attachments/assets/48132aac-43e6-4849-8bad-0950d0936e7e" />


Features
Sidebar and navigation: five pages, with a slide-out drawer on tablet and mobile
Dashboard cards: revenue, orders, active subscribers and refund rate, each with a change indicator and trend line
Analytics charts: revenue line chart with 7-day, 30-day and 12-month ranges, doughnut chart, weekday bar chart, traffic sources and checkout funnel
Tables and search filters: searchable, sortable subscriber table with status and plan filters, pagination and an empty state
User profile and settings: editable profile, notification toggles and a System / Light / Dark theme switch
Mobile responsive layout: works from phone width up to wide desktop screens
Tools and technologies
Area	Tools
Design	Figma (wireframes, design system, desktop / tablet / mobile frames)
Front end	React, JavaScript, CSS (Grid and Flexbox)
Charts	Chart.js
Hosting	GitHub Pages
Design system
Colors: neutral background and surface colors, one teal accent, and separate good / warning / critical colors, all defined as CSS variables for light and dark mode
Typography: Space Grotesk for headings, Inter for body text
Spacing: 4 px base unit (4, 8, 12, 16, 24, 32, 48)
Components: Button, Input, Select, Badge, Toggle, Segmented control, Stat card, Chart card, Table, Pagination, Sidebar, Topbar

The full token list is on the Design system page inside the app.

Responsive breakpoints
Frame	Width	Layout
Desktop	1440 px	248 px sidebar, 12 columns
Tablet	834 px	Drawer sidebar, 8 columns
Mobile	390 px	Drawer sidebar, 4 columns
Run locally

No install is needed. Download this repository and open index.html in a browser. React and Chart.js load from a CDN, so you need an internet connection.

What I learned
Building a small component library and reusing it across pages
Choosing chart types and colors that stay readable in light and dark themes
Designing tables with search, filters, sorting and empty states
Making one layout work from phone to desktop
Note

All data in the dashboard is sample data for demonstration.
