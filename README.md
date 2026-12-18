<div align="center">

<img src="favicon.svg" alt="Lostly logo" width="84">

# Lostly

**The lost and found network for Bangladesh**

Report what you lost or found, get matched automatically, and return items safely through ownership claims and private messaging.

![PHP](https://img.shields.io/badge/PHP-8.x-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-MariaDB-4479A1?logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black)
![Coverage](https://img.shields.io/badge/Coverage-64_districts-11615c)

[Features](#features) · [Getting started](#getting-started) · [How matching works](#how-matching-works) · [Project structure](#project-structure) · [Security](#security)

<br>

<img src="screenshots/home.jpg" alt="Lostly home page: 'Lost something? Let's bring it home.' with a search bar, report buttons and a possible-match card for a black leather wallet" width="100%">

</div>

---

## About

When something goes missing in Bangladesh, the owner and the finder usually have no way to reach each other. A paper poster covers one street, and a social media post is gone within a day.

**Lostly** keeps every lost and found report in one searchable place, organised by all **8 divisions and 64 districts**. Each new report is compared with reports of the opposite kind, and both people are alerted when two look like the same item. They can prove ownership with a claim, talk privately without sharing phone numbers, and mark the report resolved once the item is back home.

Lostly is a team project by **Group 6**.


## How it works

<p align="center">
  <img src="screenshots/how-it-works.gif" width="100%" alt="Animated 3D walkthrough: Rana leaves his wallet at a bus stop and reports it lost, Mitu finds it and reports it found, Lostly scores the match, Rana sends a claim and they chat, then they meet at a tea stall and the report is resolved.">
  <br><sub>Lost report → found report → automatic match → claim and private chat → reunited and resolved.</sub>
</p>

---

## Features

**Reporting and search**
- Lost and found reports with up to 4 photos, a category, location, date and an optional cash reward
- Search by keyword, type, division, category and status, with pagination. Typing a reference such as `LF-00012` opens that report directly.
- Saved reports (a watchlist) and saved searches that alert you when a matching report is posted
- A printable A4 poster for any of your reports

**Automatic matching**
- Every new report gets a score from 0 to 100 against active reports of the opposite type
- Both people are alerted, and matches appear on the report page and the dashboard

**Claims and messaging**
- Proof-based claims that the reporter approves or rejects. Approving one resolves the report and rejects the other claims.
- Private messaging for each report, with live updates and unread counters
- Public sightings and tips on a report, with an alert to its owner
- An alerts centre, and a Reunited wall of resolved reports with thank-you notes

**Members**
- A personal dashboard with statistics, pending claims, possible matches, your reports and the claims you sent
- Public profiles with activity badges such as *Returned 2 items* and *Helpful tipster*

**Administration**
- An overview with totals, reports per day for the last 7 days, the lost and found split, the resolution rate, and breakdowns by category and division
- Moderation: remove reports, review flagged posts, suspend or restore members, and grant admin rights
- A contact inbox, an activity log, a site-wide announcement banner and CSV export

**Design**
- Three colour schemes (Stone & Mocha, Mocha & Teal, Espresso & Gold), each with a dark mode, remembered for each visitor
- Responsive from phones to wide screens, with scroll animations that respect *reduced motion*
- Poppins and Inter fonts built into the stylesheet, so the site makes no external requests

---

## Built with

| Layer | Technology |
|---|---|
| Back end | PHP 8 without a framework, sessions, prepared statements with `mysqli` |
| Database | MySQL 5.7+ or MariaDB 10.3+ |
| Front end | HTML5, CSS3 with custom design tokens, Bootstrap 5.3, vanilla JavaScript |
| Fonts and icons | Poppins, Inter, SVG line icons and item illustrations |

---

## Getting started

### Requirements

- PHP 8.0 or later with the `mysqli` extension
- MySQL or MariaDB
- Apache, or any web server that runs PHP

[XAMPP](https://www.apachefriends.org) includes all three.

### 1. Download the project

Clone the repository into your web root. For XAMPP that is the `htdocs` folder.

```bash
cd C:/xampp/htdocs        # macOS: cd /Applications/XAMPP/htdocs
git clone https://github.com/Mohaimenur007/MY-PROJECT-1.2.git Lostly
cd Lostly
```

### 2. Arrange the files into folders

The files in this repository are stored in one folder, but the code loads some of them from `includes/`, `css/` and `js/`. Move them into place before you open the site.

**macOS or Linux:**

```bash
mkdir -p includes css js/vendor
mv init.php helpers.php icons.php models.php components.php header.php footer.php includes/
mv base.css bootstrap.min.css components.css extras.css fonts.css theme.css css/
mv main.js js/
mv bootstrap.bundle.min.js js/vendor/
```

**Windows (PowerShell):**

```powershell
New-Item -ItemType Directory includes, css, js\vendor -Force
Move-Item init.php, helpers.php, icons.php, models.php, components.php, header.php, footer.php includes\
Move-Item base.css, bootstrap.min.css, components.css, extras.css, fonts.css, theme.css css\
Move-Item main.js js\
Move-Item bootstrap.bundle.min.js js\vendor\
```

### 3. Create the database

1. Start Apache and MySQL from the XAMPP Control Panel.
2. Open <http://localhost/phpmyadmin> and create a database named **`lostly`** with the collation `utf8mb4_general_ci`.
3. Select it, open **Import**, and import **`lostly.sql`**.

### 4. Check the connection settings

[`db.php`](db.php) already has the XAMPP defaults:

```php
$db_host = "localhost";
$db_user = "root";
$db_password = "";
$db_name = "lostly";
```

### 5. Open the app

Go to <http://localhost/Lostly/>.

### Demo accounts

The database file includes sample reports, claims and messages, so you can try every feature straight away.

| Role | Username | Password |
|---|---|---|
| Administrator | `admin` | `admin123` |
| Members | `rana`, `mitu`, `Didar`, `sumaiya`, `tanvir` | `lostly123` |

> [!IMPORTANT]
> Before putting the site online, set `demo_mode` to `false` (this hides the demo login buttons) and change the admin password.

---

## Configuration

App settings are in `config()` in `includes/helpers.php`:

| Setting | Default | What it does |
|---|---|---|
| `per_page` | `9` | Reports per page on Browse |
| `match_threshold` | `55` | Lowest score (0 to 100) that counts as a possible match |
| `max_photos` | `4` | Photos allowed per report |
| `max_upload_bytes` | 5 MB | Largest size for each photo |
| `max_search_alerts` | `10` | Saved searches per member |
| `demo_mode` | `true` | Shows the one-click demo accounts on the login page |

Categories, divisions, districts and the colour schemes are listed in [`lists.php`](lists.php). The colours themselves, for light and dark mode, are in `css/theme.css`.

---

## How matching works

`Item::score()` in [`ItemModel.php`](ItemModel.php) compares a lost report with a found report:

| Signal | Points |
|---|---:|
| Same category | +35 |
| Same division | +15 |
| Same district, within that division | +15 |
| Found 0 to 3 days after the loss | +15 |
| Found 4 to 14 days after the loss | +10 |
| Found 15 to 45 days after the loss | +4 |
| A meaningful word shared by both titles | +20 |
| Words shared across titles and descriptions | +4 each, up to +10 |
| Found more than 2 days *before* it was lost | −15 |

The total is kept between 0 and 100. Pairs that reach `match_threshold` (55) are shown as possible matches, and both people get an alert.

### Request flow

```
Browser ─► page.php ─► includes/init.php ─► db.php · lists.php · helpers · models
                │                             (session, current user, CSRF)
                ├─ reads data through ItemModel.php and includes/models.php
                └─ renders includes/header.php ─ page HTML ─ includes/footer.php
```

Every page starts with `require "includes/init.php";`. Actions on a report, such as claim, approve, tip, flag, save and resolve, go to `ItemController.php` as `POST` requests with a CSRF token.

---

## Project structure

After step 2 of [Getting started](#getting-started), the project looks like this:

```
Lostly/
├── index.php              Home page
├── browse.php             Search, filters, pagination, saved searches
├── item_detail.php        Report page: photos, claims, tips, matches, sharing
├── report_item.php        Create or edit a report, with photo uploads
├── delete_item.php        Delete your own report
├── ItemController.php     Report actions: claim, decide, tip, flag, save, resolve
├── ItemModel.php          Report queries, photos, statistics, matching score
├── dashboard.php          Member dashboard
├── edit_profile.php       Account settings and password
├── login.php · registration.php · logout.php
├── messages.php           Inbox, chat and live updates
├── alerts.php             Alerts and saved searches
├── saved.php · member.php · reunited.php · poster.php
├── admin.php              Admin panel and CSV export
├── page.php               About, FAQ, Safety, Terms and Privacy
├── contact.php            Contact form, delivered to the admin inbox
├── db.php                 Database connection and helper class
├── lists.php              Categories, divisions, districts, colour schemes
├── lostly.sql             Database schema and demo data
├── favicon.svg
├── includes/
│   ├── init.php           Session, security headers, current user
│   ├── header.php         Page head, navigation, notifications
│   ├── footer.php         Footer, confirm dialog, scripts
│   ├── helpers.php        config(), escaping, URLs, CSRF, formatting
│   ├── models.php         User, Claim, Message, Notification, Flag, Upload
│   ├── components.php     Report cards, stat tiles, banners, badges
│   └── icons.php          SVG icons and item illustrations
├── css/                   bootstrap · fonts · theme · base · components · extras
├── js/
│   ├── main.js            Validation, dark mode, colour schemes, chat, animations
│   └── vendor/            Bootstrap bundle
└── uploads/items/         Report photos, created automatically on the first upload
```

---

## Database

| Table | Holds |
|---|---|
| `users` | Accounts, contact details, role, suspension and privacy setting |
| `items` | Lost and found reports: cover photo, status, views, reward, resolution note |
| `item_images` | Extra photos for a report |
| `claims` | Ownership claims with a *Pending*, *Approved* or *Rejected* status |
| `messages` | Private messages between two members about one report |
| `comments` | Public sightings and tips |
| `notifications` | Alerts for matches, claims, tips, saved searches and admin actions |
| `saved_items` | Members' watchlists |
| `search_alerts` | Saved searches |
| `flags` | Posts reported to the admins |
| `contact_messages` | The contact-form inbox |
| `admin_log` | A record of admin actions |
| `settings` | Site settings such as the announcement banner |

Foreign keys use `ON DELETE CASCADE`, and deleting a report also removes its photos from disk.

---

## Security

- **SQL injection:** every query is a prepared statement with bound parameters.
- **Cross-site scripting:** user content is escaped with `htmlspecialchars` before it is shown, and chat updates are inserted as plain text.
- **CSRF:** every form that changes data carries a per-session token, checked with `hash_equals`.
- **Passwords:** hashed with `password_hash()` and checked with `password_verify()`.
- **Sessions:** `HttpOnly` and `SameSite=Lax` cookies in strict mode. The session ID changes at login, and suspended members are signed out at once.
- **Login attempts:** after 5 failed logins, the form is locked for 60 seconds.
- **Uploads:** each photo is checked by its real image type (JPG, PNG or WEBP), limited to 5 MB and saved under a random name.
- **Access control:** only owners can edit, delete, resolve or print their reports. Conversations are limited to the two people involved, and admin pages require the admin role.
- **Headers:** `X-Content-Type-Options`, `X-Frame-Options` and `Referrer-Policy` are sent with every page.

> [!TIP]
> On a public server, add `.htaccess` rules that block direct browser access to `includes/` and `lostly.sql`, and that stop scripts from running in `uploads/`.

---

## Deployment

Lostly runs on any host with PHP 8 and MySQL, such as InfinityFree or cPanel hosting:

1. Create a MySQL database in the hosting panel and import `lostly.sql` with phpMyAdmin.
2. Put the host's database details in `db.php`.
3. Upload the project, arranged as in step 2 of [Getting started](#getting-started), to `htdocs` or `public_html`.
4. Make sure the web server can write to the project folder, so it can create `uploads/items/`.
5. Set `demo_mode` to `false` and change the admin password.

---

## Roadmap

- [ ] Email alerts for matches and claims
- [ ] Bangla (বাংলা) interface
- [ ] A map of reports by district
- [ ] Image similarity in the matching score
- [ ] Password reset by email
- [ ] An API for a mobile app

---

## Team

Built by **Group 6**.

| Name | Role | GitHub |
|---|---|---|
| Mohaimenur Rahman | Full-stack development | [@Mohaimenur007](https://github.com/Mohaimenur007) |

---

## License

**All rights reserved.** © 2026 Mohaimenur Rahman Mahin. You are welcome to view this repository, but you need my written permission to copy, download for reuse, modify or share any part of it. To ask, email [mohaimenurrahmanmahin6883@gmail.com](mailto:mohaimenurrahmanmahin6883@gmail.com). See [LICENSE](LICENSE) for the full terms.

## Acknowledgements

- [Bootstrap](https://getbootstrap.com) (MIT License)
- [Poppins](https://fonts.google.com/specimen/Poppins) and [Inter](https://rsms.me/inter/) (SIL Open Font License)
- Line icons based on [Lucide](https://lucide.dev) (ISC License)
- Badges by [Shields.io](https://shields.io)

<div align="center">
<br>
<sub>Made in Bangladesh · © 2026 Lostly · Group 6</sub>
</div>
