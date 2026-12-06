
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

Theme: Red / Gray / Black

Primary: #9E1919
Secondary: #E2E1D9
Accent: #9E1919
Background: #E2E1D9
Surface: #E2E1D9
Text: #1C1B14
Muted: #625F57
Warning: #E6A23C
Error: #9E1919

Design Guidelines:
- Use red for primary buttons and important actions.
- Use gray for backgrounds and secondary surfaces.
- Use black for primary text and headings.
- Maintain sufficient contrast between text and backgrounds.
- Keep the overall interface clean and readable.


## 4. Typography
Font: Anuphan or IBM Plex Sans Thai

H1: 28px
H2: 22px
H3: 18px
Body: 16px
Caption: 14px
Small: 12px


## 5. Screens

### PUB-01 Home
Purpose: Main dashboard for citizens.

Components:
- PM2.5 reading card
- Monitoring station name
- Last updated timestamp
- Navigation to Knowledge and Incident sections

### PUB-02 Knowledge List
Purpose: Display environmental knowledge articles.

Components:
- Article cards
- Article title
- Article description
- Navigation to article details

### PUB-03 Knowledge Detail
Purpose: Display full environmental knowledge content.

Components:
- Article title
- Article content
- Back navigation
- Link to related quiz

### PUB-04 Quiz
Purpose: Test user understanding of environmental knowledge.

Components:
- Quiz questions
- Answer choices
- Answer selection
- Quiz result

### PUB-05 Incident Form
Purpose: Allow citizens to record environmental incidents.

Components:
- Incident type
- Date and time
- Location
- Description
- Optional image upload
- Review button

### PUB-06 Incident Review
Purpose: Allow users to review incident information before saving.

Components:
- Entered incident information
- Edit button
- Confirm save button

### PUB-07 Incident History
Purpose: Display previously saved incidents.

Components:
- Incident list
- Incident date and time
- Incident type
- Navigation to incident details
- Empty state

### PUB-08 Incident Detail
Purpose: Display details of a selected incident.

Components:
- Incident information
- Location
- Description
- Attached image (if available)
- Navigation to Message Preview

### PUB-09 Message Preview
Purpose: Prepare a Thai report message for users.

Components:
- Generated Thai report message
- Message preview
- Copy button
- User review before copying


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
