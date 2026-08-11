# CarePulse — Hospital Appointment Booking

A simple, clean appointment booking site: patients sign up, pick a problem, choose a
doctor, choose a time, and the appointment details are sent to the hospital's WhatsApp
number. White / blue / pink theme, no build tools required.

## Files

```
index.html        Main booking flow (5 steps)
admin.html         Local log of bookings made on this device/browser
css/styles.css      All styling (theme colors, layout, components)
js/doctors.js       Departments, doctor list, and the WhatsApp number — edit this to customize
js/script.js         App logic (steps, validation, slots, WhatsApp message)
```

## How booking → WhatsApp works (please read)

GitHub Pages only hosts **static** files — there's no server to run, so the site can't
send a WhatsApp message on its own or write to a shared cloud database automatically.
To work within that, this site uses:

- **WhatsApp Click-to-Chat**: when a patient confirms, the site opens WhatsApp (app or
  web) in a new tab with the message already typed out, addressed to
  **+91 95395 06561**. The patient just taps **Send**. This is the standard,
  reliable way to do this without a backend.
- **Local record (`localStorage`)**: each booking is also saved in the patient's own
  browser and viewable at `admin.html`. This is only visible on that one device — it is
  **not** a shared/central database. Think of it as a receipt, not a system of record.
  The WhatsApp message is the actual source of truth for the hospital.

If you want appointments to land in one real, shared database (so staff can see every
booking from anywhere, send auto-replies, block out doctors' calendars, etc.), you'd
need a small backend — e.g. a free Firebase project, Google Sheets + a script, or
Airtable. Happy to help you wire one of those up if you want that next step; just say
the word.

## Customize

Open `js/doctors.js`:

- **`DEPARTMENTS`** — the list of "problems" patients can choose from.
- **`DOCTORS`** — each doctor's name, department, qualification, working days
  (`0`=Sun … `6`=Sat) and working hours. Time slots are generated automatically in
  30-minute steps within those hours.
- **`CLINIC_WHATSAPP_NUMBER`** — the WhatsApp number appointments are sent to, in
  country-code format with no `+`, spaces, or dashes (currently `919539506561` for
  +91 95395 06561).

Colors live at the top of `css/styles.css` under `:root` (`--blue`, `--pink`, etc.) if
you want to adjust the theme.

## Run it locally

No build step needed — just open `index.html` in a browser. For a closer-to-production
test (some browsers restrict local file access), serve it with any static server, e.g.:

```
python3 -m http.server 8000
```

then visit `http://localhost:8000`.

## Host on GitHub Pages

1. Create a new GitHub repository and push all these files to it (keep the folder
   structure as-is).
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to `Deploy from a branch`, choose the
   `main` branch and `/ (root)` folder, then **Save**.
4. Wait a minute, then your site will be live at
   `https://<your-username>.github.io/<repo-name>/`.

## Notes

- Phone numbers, ages, and required fields are validated before moving to the next
  step.
- Time slots automatically hide once they're in the past for the current day, and the
  date picker won't let patients pick a date before today.
- The site is responsive down to small mobile screens.
