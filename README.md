# CampusEvents — University Event Management

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Open%20App-06b6d4?style=for-the-badge)](https://mushrat001.github.io/CampusEvents/)

A responsive, single-page web app for discovering, organizing, and managing university events. Built for **Pundra University of Science and Technology**, it lets organizers publish events, handle registrations, post announcements, and track attendance, while students can browse and register for events.

Everything runs in the browser with no backend. Data is saved to `localStorage`, so it persists between visits on the same device.

**Live demo:** https://mushrat001.github.io/CampusEvents/

> Click **Explore Demo Dashboard** on the home screen to jump straight in with pre-loaded sample data.

---

## Features

- **Event publishing:** Organizers can create events with title, category, department, date, time, venue, capacity, and description.
- **Online registration:** Students can register for or cancel registration from any event card.
- **Participant management:** View the roster for each event, search by name, ID, or department, add participants, change status (Confirmed / Checked In / Waitlisted), and remove participants.
- **Event announcements:** Post notices with a priority level (Info, Schedule Update, Urgent), either for a specific event or for all events.
- **Attendance tracking:** Live roll-call with Present/Absent toggles, a live attendance-rate progress bar, and filters.
- **CSV export:** Download an attendance report for any event.
- **Role switching:** Toggle between **Organizer** and **Student** views with one click.
- **Search and filters:** Filter events by category (Competition, Workshop, Seminar, Cultural, Sports) and search by title, venue, or department.
- **Demo mode:** Instant sign-in as an Organizer with sample campus events.
- **Modern dark UI:** Responsive layout, toast notifications, and modal forms.

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Markup | HTML5 |
| Styling | [Tailwind CSS](https://tailwindcss.com/) (via CDN) + custom CSS |
| Logic | Vanilla JavaScript (ES6+) |
| Font | [Inter](https://fonts.google.com/specimen/Inter) (Google Fonts) |
| Storage | Browser `localStorage` |
| Hosting | GitHub Pages |

No build tools, frameworks, or package installs are required.

---

## Getting Started

### Run locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/mushrat001/CampusEvents.git
   cd CampusEvents
   ```

2. **Open the app**

   Open `index.html` in your browser by double-clicking it.

   Or serve it with a local server:
   ```bash
   # Python
   python -m http.server 8000

   # Node
   npx serve
   ```
   Then visit `http://localhost:8000`.

> An internet connection is needed on first load for the Tailwind CSS and Google Fonts CDNs.

### Deploy your own copy with GitHub Pages

1. Fork or push the project to your own GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Select the `main` branch and the `/ (root)` folder, then click **Save**.
5. After a minute or two, your site will be live at `https://YOUR-USERNAME.github.io/YOUR-REPO/`.

---

## How to Use

### Organizer
1. Click **Explore Demo Dashboard**, or log in and choose the **Organizer** role.
2. **Events:** Click **Publish Event** to create an event.
3. **Participant Management:** Pick an event, then add participants, update statuses, or remove entries.
4. **Announcements:** Write a notice, choose its target event and priority, and publish it.
5. **Attendance Tracking:** Mark participants Present or Absent, then click **Export CSV**.

### Student
1. Log in or register with the **Student** role (or click the role badge in the navbar to switch).
2. Browse or search events.
3. Click **Register Now** to join an event, or **Registered** to cancel.

---

## Data Storage

All data is stored in your browser. The app uses two `localStorage` keys:

| Key | Contents |
|-----|----------|
| `campusevents_pundra_v1` | Events, participants, announcements, and registrations |
| `campusevents_session` | Current signed-in user |

To reset the app to its default sample data, clear these keys in your browser's DevTools (**Application → Local Storage**) and reload the page.

---

## Project Structure

```
CampusEvents/
├── index.html    # Complete app: markup, styles, and JavaScript
└── README.md
```

---

## Notes and Limitations

- This is a front-end demo. **Login is simulated**: any ID/email and password will work, and no passwords are stored or checked.
- The "Forgot password" flow only shows a confirmation message; no email is sent.
- Data lives only in the current browser and is not shared between users or devices.
- To make it production-ready, add a backend (for example Node.js/Express or Flask with a database) and real authentication.

---

## Roadmap Ideas

- Real authentication and a backend database
- Email notifications for announcements
- QR-code check-in for attendance
- Event editing and deletion
- Waitlist auto-promotion when capacity opens up
- Calendar view and `.ics` export

---

## Author

**Shamiul Islam Shanto**

Repository: [mushrat001/CampusEvents](https://github.com/mushrat001/CampusEvents)

---

## License

This project is open source and available under the [MIT License](LICENSE).
