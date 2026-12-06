
# AirWitness - Design Handoff

## 1. Project Overview
Project: AirWitness
Type: Public Environmental Website
Design Approach: Mobile-first Responsive Design

Purpose:
Help citizens monitor PM2.5, learn about pollution,
record incidents, view history, and prepare report messages.

## 2. Design Reference
Figma:
https://www.figma.com/design/EPGvopNUivET7HhHil23Lq/Tankhun-BAENGSUNTIA-s-team-library

Mobile Frame: 390 x 844 px
Desktop Frame: 1440 px

## 3. Color System
Primary: #176B55
Secondary: #2A9D8F
Accent: #4A90C2
Background: #F7F9F8
Text: #24312D
Muted: #75817C
Warning: #E6A23C
Error: #D9534F

## 4. Typography
Font: Anuphan or IBM Plex Sans Thai

H1: 28px
H2: 22px
H3: 18px
Body: 16px
Caption: 14px
Small: 12px

## 5. Screens
PUB-01 Home
PUB-02 Knowledge List
PUB-03 Knowledge Detail
PUB-04 Quiz
PUB-05 Incident Form
PUB-06 Incident Review
PUB-07 Incident History
PUB-08 Incident Detail
PUB-09 Message Preview

## 6. Main User Flow
Home -> Knowledge -> Article -> Quiz

Home -> Incident Form -> Review
-> History -> Detail -> Message Preview

## 7. Functional Requirements

Home:
- Display PM2.5 data
- Show station name and timestamp
- Handle unavailable data

Knowledge:
- Display articles
- Open article details
- Support quiz navigation

Incident Form:
- Incident type
- Date and time
- Location
- Description
- Optional image

Incident Review:
- Display entered information
- Allow editing
- Confirm saving

History:
- Display saved incidents
- Open incident details

Message Preview:
- Generate Thai report message
- Allow user to review
- Copy message

## 8. Important Data Rules
- Separate user input from station readings.
- Include PM2.5 unit and timestamp.
- Never display fake readings.
- Missing data must not become zero.
- No automatic report submission.
- Protect private incident history.

## 9. UI States
- Loading
- Empty
- Error
- Success
- Disabled

## 10. Responsive Requirements
- Mobile-first
- Desktop adaptation
- Touch-friendly buttons
- Consistent spacing
- Readable Thai typography
