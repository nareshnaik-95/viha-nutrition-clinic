# Features

## Page sections, in order

1. **Navigation bar:** Programmes, How it works, Plans, Visit us, FAQ, "Request a call back" and "Book now".
2. **Hero and stats:** three languages, a 24/7 AI receptionist, clinic hours and weekly follow-up check-ins.
3. **AI receptionist box:** English, Hindi and Telugu; the team confirms by phone or WhatsApp; reschedule by chat or call.
4. **Programmes:** eight cards. Each says "Fee confirmed at consultation".
5. **BMI calculator**
6. **How it works** and a **sample day** meal plan
7. **Facts Panel:** an inline SVG chart.
8. **Client dashboard:** see below.
9. **Plans:** three plans with the price shown as "Ask the doctor".
10. **Dietitian section:** placeholders ([YOUR NAME], qualifications, specialities) for the demo.
11. **FAQ**
12. **Visit us:** address, hours, "How booking works" and the booking form.
13. **Footer** with a WhatsApp link and a "Call now" bar.

## Client dashboard

All of it works and is saved in the browser under the key `viha_dash_v1`.

- **Log a meal:** name, calories, protein, carbs and fats. The calorie ring and macro bars update at once.
- **Goals:** open the goals box to change the daily calorie and macro targets.
- **Weight chart:** log a weight and the chart redraws.
- **Water:** tap the glasses to count them.
- **28-day adherence grid:** tap a day to cycle its status.
- **Clear all meals** and **Reset dashboard to sample data** buttons.
- Sample data: 1,450 kcal (P 85, C 160, F 45) against goals of 2000 / 110 / 220 / 65.

## Call-back popup

- Opens 20 seconds after load, or when the mouse leaves toward the tab bar. It shows once per session (`viha_cb_seen`).
- Also opens from the "Request a call back" menu button.
- Fields: name, 10-digit phone, a "solve to verify" sum, and a consent tick box. Submit stays disabled until all are valid.
- Closes with the × button, a click outside, or Esc.
- Submitting opens WhatsApp with the name and number. **This is not an AI call.** A person at the clinic calls back.

## Booking form

Name, phone, goal, preferred date and message. `submitForm()` opens WhatsApp with the details when `WA_NUMBER` is set.

## Other

- Floating "Chat on WhatsApp" button (bottom left)
- Page title, meta description, Open Graph tags, theme colour and an inline SVG favicon
- Voice widget at the bottom right (see `VOICE-AGENT.md`)
- The spelling is consistent ("Programmes") and the wording was checked with the humanizer skill
- Client stories were removed on purpose, because they held made-up reviews

## Known limits

- Doctor details are placeholders.
- No photos yet.
- The call-back popup sends a WhatsApp message, not an automatic call.
