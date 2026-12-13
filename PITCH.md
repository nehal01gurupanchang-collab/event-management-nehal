# 5-Minute Presentation Script (AWS Build Sprint)

**0:00 – Problem (30 sec)**
Events run on scattered forms, WhatsApp groups and spreadsheets. Organisers lose track, participants miss updates.

**0:30 – Solution (30 sec)**
EventVerse is one system for both sides: participants discover and register, organisers publish and manage.

**1:00 – Participant demo (1.5 min)**
1. Home: show the Event Ring and Event Universe.
2. Open an event: photo, agenda, speakers, calendar button.
3. Register: use the 🎤 mic on a field, go through the 3 steps, confirm.
4. Show the QR ticket, confetti, level-up and XP in My Tickets.

**2:30 – Organiser demo (1.5 min)**
1. Switch to Organiser.
2. Dashboard stats and chart.
3. Create an event with the wizard (live preview + photo).
4. Open registrations, approve a waitlisted user, export CSV.
5. QR check-in with the ticket ID, then post an announcement.

**4:00 – USPs (45 sec)**
3D Event Ring, voice-fill forms, AI Matchmaker, clash detection, waitlist auto-promotion, gamified profile.

**4:45 – Close (15 sec)**
Tech: zero-backend, deploys on Vercel in one click. GitHub + live link submitted. Thank you!

## Likely judge questions
- **Why localStorage?** Instant demo with no setup; the data layer is isolated so Firebase or Supabase can replace it.
- **How would it scale?** Move storage to a database, add real auth, real payments and email or SMS tickets.
- **Is voice input reliable?** It uses the browser Web Speech API (Chrome / Edge) and falls back to normal typing.
