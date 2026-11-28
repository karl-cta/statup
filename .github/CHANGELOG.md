# Changelog

All notable changes to Statup are listed here. Since 1.0, Statup follows semantic versioning: the first number changes when an installer has to act or loses something, the second for new features that change nothing for an existing install, the third for fixes.

## 1.1.0, 2026-11-28

- **Clear all** at the top of the notifications bell empties your list.
- `ammonia` 4.2.5, after the security advisory of November 12 (RUSTSEC-2026-0533).
- `lettre` 0.11.24, after six security advisories of November 17 on sending email (RUSTSEC-2026-0560 to RUSTSEC-2026-0565).
- `url` 2.5.9 and `cookie` 0.18.3, after the security advisories of November 20 and 23 (RUSTSEC-2026-0592, RUSTSEC-2026-0594): a monitored address made of nested `blob:` prefixes could stop the checks.
- The Nix package builds again on a recent nixos-unstable, with the SQLite of nixpkgs.
- In Safari on iPhone, the From and To dates of the events and Journal filters no longer run off the screen.
- On a phone, a service opens its own page, with what its side panel shows on a computer: its state, its days, its detected outages and its latest events. It used to open the list of its events.
- The menu of a phone is lighter: the language is one row that unfolds the list in place, the dark theme a switch, and the account a single row to your profile, with **Sign out** under it.

## 1.0.0, 2026-11-06

- Password reset and subscription links are checked against a fast hash of their long random secret: a flood of made-up links can no longer keep the server busy while sign-ins wait. A link sent before the upgrade has to be asked for again.
- On Windows, `install.ps1` refuses a folder that another account made or that holds a link, and closes the program folder before copying Statup into it.
- A backup that holds a view, a trigger or a virtual table Statup did not write, or whose own tables are not the ones Statup writes, is refused before anything in it is read, so a crafted file can no longer hang the server during a restore.
- A new service shown to members only or to a group is restricted from its first instant: it is no longer public for a moment while it is saved, nor left public when saving fails halfway.
- A line Statup cannot read in its settings file is named by its key in the error, no longer printed whole: a value with a missing quote, a password included, stays out of the logs.
- The pages that show the address of an alert channel are no longer kept in the browser's cache, since that address can hold a secret.
- On Linux, a backup file can be read by its owner only, and the temporary copies of a backup or a restore sit in a folder only Statup opens, since a backup holds every password hash and channel address.
- On Linux, `install.sh` refuses a program folder inside the data or backup folder, or not owned by root, since it writes there as root at each update.
- Changing the language on the API keys, Widget, Journal, Backups, group, folder, notices, import, forgotten password, password reset and restore pages now stays on that page instead of going back to the dashboard. On the password reset page, the link from the email keeps working.
- **My profile** asks for the current password before a new email address is saved: the password reset links go to it, so a session left open is no longer enough to take an account.
- The choices of a drop-down menu show the hand pointer on hover, like every other button.
- On the **API** page, each key shows its details on one line and its actions under **Manage**. The email subscribers show on one line too, and **Remove** asks under its button. The type and language menus of an alert channel, and the state menu of an update, are as wide as their longest choice.
- Keyboard and screen readers: the side panel keeps the focus, and Escape closes the innermost menu or question first. The focus stays in place after posting an update, hiding or adding a block, or removing an access. Fields and menus show their focus in Windows high contrast, and a changed page state, the count of a filtered Journal and a published update are read out.
- `statup restore` says when the file it is given does not exist, instead of calling it not a Statup backup. The example of the command from source names the `backups` folder.
- Statup now embeds SQLite 3.51.3 instead of 3.46.0, which fixes a flaw a crafted backup could reach during a restore (CVE-2025-7709). Building Statup from source needs Rust 1.94 or newer.

## 0.12.0, 2026-11-02

- An icon or a logo can weigh up to 1 MB, instead of 256 KB. Behind nginx, `client_max_body_size` lets it through, as the reverse proxy page now shows.
- On the **Services** page, the state menu of a service is as wide as its longest state, no wider.
- **Status widget**: a small box to paste into an intranet or a wiki, which repeats the banner of the page (everything works, the worst open incident, maintenance under way or announced) and refreshes itself every minute. **Settings › Widget** shows it in light, dark or following the device, gives the address and the HTML code to paste, and changes its private link, which shows what a member sees and never a service restricted to a group.
- On Windows, `install.ps1 -Uninstall` waits up to 30 seconds for Windows to remove the service, so an install right after it usually finds none, and says so when another program still holds the service open.

## 0.11.0, 2026-10-30

- **Backups**: Statup backs itself up every night at 03:00 and before each upgrade, keeping the latest seven, without stopping. **Settings › Backups** sets when (every day, every week or never), at what time and how many are kept, lists the backups with **Download**, and downloads a new one on the spot. On a new server, **Restore a backup** on the first screen brings an instance back from a file of this computer or from the backups already on the server. `statup backup` and `statup restore` do the same on the command line, and `--env <file>` reads the settings from a file of your choice. A backup is one SQLite file, written to `BACKUP_DIR`, a `backups` folder next to the database by default.
- **Archives**: each release ships ready-to-run archives for Linux (x86_64 and aarch64) and Windows (x86_64), with their SHA-256 checksums.
- **Linux without Docker**: `install.sh` installs Statup as a systemd service in one command, asking each choice with its default (folders, port, listening address, account, firewall) or taking them as options, checks the download against its checksum, and updates Statup when run again. A `statup` command runs backups and the other maintenance commands as the service account.
- **Windows Server without Docker**: `install.ps1` installs Statup as a Windows service in one command, restarted by Windows after a failure, asking each choice with its default (folders, a share for the backups, port, listening address, the account of the service, the firewall and its profiles) or taking them as parameters, checks the download against its checksum, and updates Statup when run again. `statup service` runs it under the service manager, with its log in `statup.log` next to the database.

## 0.10.1, 2026-10-28

- With a colour chosen in **Settings**, the dot and the last letter of the Statup mark take it too, and each swatch shows its name in a bubble on hover instead of a line under the row. On a phone the swatches sit in two rows of six, and no bubble stays after a tap.
- In **Settings**, the border of a hovered **Ambiance** or **Page access** choice no longer slips under the chosen one.
- The event form keeps each box at the width of what it holds: the start's date and time, the estimated end, and the title and text at a reading width. A list of services keeps its states clear of the scroll bar in Safari.

## 0.10.0, 2026-10-28

- A maintenance announced ahead can **Repeat** every week or every month, on the day picked: it is announced once, then each session comes, starts and ends on its own, without a message. **Stop repeating** on a session's page ends it, and **Apply to the following ones too** carries an edit to the next sessions. The banner never announces a repeating maintenance ahead, and the **Maintenance** block shows its next and latest sessions only. The database is upgraded on start.
- A maintenance still to come can be added to Outlook, Apple Calendar or Google Calendar from its page, with **Add to my calendar** under its state: Outlook and Apple download a calendar file, Google Calendar opens with the event filled in. The entry is a copy, so a later move or cancellation does not change it.
- **Settings** gives the page the colours of its organisation: a **Colour** among twelve, worn by the main buttons, the ticked boxes, the chosen options and the line under the header, and an **Ambiance** among four (Sand, Mist, Paper, Pebble) for the ground and the cards, each drawn for the light and the dark theme. A choice shows on the settings page as soon as it is picked; the colours of the states never change. An existing page keeps its look until a choice is saved.
- **Settings** lists its pages under **Management** beside the **General** card on a wide screen, the **General** card keeps each name beside its control and says when changes are not saved yet, and **Version** always leads to the published versions.
- The event form fits its content: the start of a maintenance is a box the width of a date with the time beside it, and a maintenance lists its services across the whole form, so neither column ends on a gap.

## 0.9.0, 2026-10-27

- Clearer wording in Settings, the Journal, Alerts and the profile, in every language: one word for each thing (**SMTP server**, **Page URL**, **Webhook URL**, **Send a test**), Journal **entries** and a **Capture level**, and the reasons a message failed said plainly.
- Clearer wording on the dashboard, the events, the subscription pages and emails, and the error pages, in every language: **updates** rather than news, **Delete** where something is deleted, and shorter confirmations.
- Clearer wording in the first setup and the first steps after it, in every language; the name field now shows a person's name as its example, not a user name.
- An HTTP API, with keys made in **Settings**, **API**. With a key, a script or a tool does what an editor does: it reads the services and the events, adds a service and sets its state, publishes an incident, a maintenance or an announcement and posts its updates, with the alerts the page sends, signed with the key's name in the timeline and the Journal. Monitoring tools report a service down or back up at one address, in Statup's own format or in the one of Prometheus Alertmanager, Grafana or Uptime Kuma, and Statup shows it as an outage its checks found: **Detected automatically**, alerts, and an incident ready to publish. An administrator makes a key with a name, sees it once, masked behind **Show** and **Copy**, and can **Regenerate** or **Revoke** it; only a hash of each key is kept. The database is upgraded on start.
- **Import from Uptime Kuma**, under **New** on the Services page: paste the URL of a Kuma status page, tick its groups, and Statup creates a folder for each group and a service for each monitor, under the same names, so Kuma's alerts find them. Importing again adds only the new monitors; nothing is renamed, moved or deleted, and no secret is kept.
- Fixed: when Statup itself is off the network (no route, or no name server answering), its checks pause for as long as that lasts instead of declaring every service down after five minutes; the Journal records when the network went and when it came back, and **Test** gives these two reasons.
- Detected outages explained and erasable. A day coloured by a detected outage reads **No answer for** and its length; a click on it, on the dashboard or in a service's side panel, shows that day's outages, with the reason for members and a link to the Journal for administrators. **It was not an outage** lets an editor erase an ended outage, and with it, ticked by default, those of the services that fell at the same moment. The database is upgraded on start; outages recorded before keep no reason.
- A clearer channel form in **Alerts**: the name field reads **Name in Statup**, with an example for each type, and an ntfy address starts with `https://ntfy.sh/`, so only the topic is left to type; the topic alone is accepted too.
- Clearer lists in **Alerts** and **Team**. A channel shows a plain icon for its kind of tool, what it receives, and its last message on the right; its name opens it. A member shows their address, role and last visit under their name, and **Manage** opens their role, the password reset and **Disable** in one panel.

## 0.8.0, 2026-10-25

- Email subscriptions. On **Get notified**, a visitor types their address, ticks incidents, maintenance or announcements and confirms through the link emailed to them; a signed-in member subscribes at the address of their account, with nothing to confirm. Each one then receives an email when an incident is opened or a maintenance announced, at each update, when it ends, for its report and for each announcement, in their language and naming only the services they may see. Every email ends with an unsubscribe link, and mail clients may offer their own button when the page is served over https. Administrators see the subscribers from the Alerts page, can remove one, and open subscriptions to visitors there: they are closed on a new instance. Offered only with a mail server (`SMTP_HOST`); the database is upgraded on start.
- One layout for every screen. A page head holds at most **Arrange** and **New** on the right, or the settings of the page's object in one grey line with **Change**; nothing sits under a title any more. Every list lives on a card whose head gives its title, its count and its one action: **New member** and **New channel** open their form at the head of their card, closed on arrival, and the count of the events list and the Journal moves into the head of their results, beside the Journal's **Export**. On the Services page, **Change order** becomes **Arrange**, as on the dashboard, and **New** offers a service or a folder; the icon library is reached from a service's icon choice, **Manage your icons**, and lists its icons as rows. A folder's name and visibility are saved together from **Change**, a group's **Rename** sits at the right of its name, and an event's report is edited from its own card. Row actions are words, **Disable** and **Delete** in red; cards share one inner edge and one head height; what opens shows the same arrow. Settings drops its help sentences, and the page access setting is called **Page access**, **Members only** or **Public**, everywhere.
- Fixed: two people giving a folder or a group the same name at the same moment no longer get an error page; the second is told the name is taken, as anyone else would be.
- Fixed: after a folder or a service is deleted, the notice says "Folder deleted." or "Service deleted." without taking a name from the page address, which a forged link could fill with any name.

## 0.7.2, 2026-10-22

- Certificates issued through the emSign intermediates, whose private keys were made public in October, are now refused when Statup checks a site, sends an alert or reaches the mail server (RUSTSEC-2026-0381, RUSTSEC-2026-0382). The other libraries move to their latest compatible versions.
- The Docker image takes Alpine's latest security fixes (zlib, musl), in parts of the system that Statup itself does not use.

## 0.7.1, 2026-10-20

- Statup runs on NixOS: a flake in the repository builds the package and provides a `services.statup` module, with every setting under `settings`, secrets in an `environmentFile`, the data in `/var/lib/statup` and the firewall closed unless `openFirewall` is set. Contributed by @bdeightn, built and booted on a NixOS machine by the checks of each change, and described on a new NixOS page of the documentation.
- The Docker image runs on Alpine 3.24, supported until June 2028: Alpine 3.21 stops receiving security fixes on November 1, 2026.

## 0.7.0, 2026-10-19

- Groups of users decide who sees each service. Administrators create groups in Settings → Team, add or remove readers from each group's own page, and open restricted folders and services to the group from there or take them away; opening never hides a service from anyone. A service's form sets its visibility: Public (the default), Members (signed-in members, when the page is open to everyone) or Restricted to chosen groups and members, shown as tags with a search when there are many, and a sentence saying how many members will see it. Incidents, maintenance and announcements follow their services; editors and administrators see everything; someone who may not see a service finds no trace of it, and the feed always shows what a visitor without an account sees. The journal records group changes and who sees a service. The database is upgraded on start, and every service stays visible to everyone until you choose otherwise.
- Folders of services. The Services page shows one card per folder, after the services in none; editors create a folder there, choose the order of the folders with the arrows, and manage each folder on its own page: rename it, add and remove services, delete it. A folder sets the visibility its services inherit; a service with a restriction of its own keeps it, and a service taken out of a folder, or left by a deleted one, keeps who could see it. The dashboard titles each folder for those who see one of its services, the form of an event lists the services under their folders with a box that checks a whole folder and a search past eight services, and the journal records folder changes.
- Team and Services pages: shorter, more precise wording (Reset password, URL, Host), help sentences removed where a setting speaks for itself, a member's password reset or disabling confirmed in a panel under its button, and only the chosen role described when adding a member.
- The journal's Edit link is underlined again on hover and while its menu is open.
- A service name with invisible control characters is refused, as member, group and folder names already are.
- The self-hosting guide is now the documentation at statup.dev/docs, in English and French, kept in the repository and published with each release. The README and the example settings say "Alerts" and "channels", as the app does.
- Signed-in members find a "Documentation" link in the footer, and the texts that sent readers to the documentation (a forgotten password without email, the webhook format, email without a mail server) now link to the right page.
- `ammonia` 4.2.4, after the security advisory of October 16 (RUSTSEC-2026-0373).

## 0.6.0, 2026-10-16

- A Journal page for administrators, in Settings: what members changed, sign-ins, outages with the address checked and the reason, alert messages that did not leave, and the app's errors, day by day, in the reader's language, with lines that repeat folded into one, filters and an export. Essential, the default, keeps the large changes and the real problems; Detailed keeps everything from the moment it is chosen. Lines are kept 90 days by default. The server output shows the same lines, in clear words.
- The delay before an outage is typed in its sentence, without a box.
- Administrators arrange the dashboard from the dashboard itself: an "Arrange" button sits beside "New event", turns the page title into "Arrange the blocks" and gives way to "Done" in the same place; Escape also leaves. Not offered on a phone, where every block takes the full width.
- Each action has one way in and one name: the settings no longer repeat "Arrange the blocks", the icons page opens from the Services page (where editors, who may use it, can reach it), the page that sends to Teams, Slack or email is called "Alerts" and each of its entries a "channel", so "Notifications" now only means the bell, and adding a service reads "New service" everywhere. An event's progress is called "Progress" on every screen, and its side panel links to "Open the page".
- A saved event template can be removed from the "Start from a template" menu. A closed event tells editors that only an administrator may still change it, and a service with events says why it cannot be deleted. Texts that name a settings page now link to it.
- The general settings (instance name, logo, time zone, who can see the page) are saved together with one "Save" button, and leaving the page with unsaved changes asks first; choosing "Everyone" no longer opens the page on a single click.
- An event opened from a service's side panel leads back to that service, and the side panel of an event offers the step that follows it ("Write the report" once an incident is resolved, "Publish what's new" after a maintenance), taken on the event's page.
- First launch and the settings use the same words in the same order: "Page name", "Choose a logo", and "Members only" before "Everyone".
- Fixed: an update posted from an event's own page now confirms it is published, as a new event already did.
- Fixed: the logo picked at first launch shows in the preview before it is saved, instead of an empty square.

## 0.5.0, 2026-10-14

- An incident can say when its next update is due: when declaring it or posting an update, write a delay ("30 min", "1 h") or a time ("14:30"). Its page and side panel say it after the age of the last update ("last update 12 min ago, next due at 14:30"), and the status banner gives it its own line under the incident ("update due at 14:30", then "update due 20 min ago" once the time has passed without news). A service's state reads larger in the banner. A delay is offered again with the following update, so a steady rhythm needs no retyping; resolving the incident drops it. The database is upgraded on start.
- The library that cleans the text of updates moves to its latest major version, which fixes two flaws in options Statup never turns on (SVG animations and style attributes).
- The library that encrypts Statup's outgoing connections (notifications, checks) moves to its latest patch, which fixes four flaws reported on 14 October.
- Editors and administrators have a bell in the masthead: a count of unread notices, the latest ones under it, and a page that keeps them 30 days. It tells the member who announced an incident's next update when that update is 5 minutes late (also by email, once, with a mail server set), every editor when the checks find a service down, and the administrators when a destination refuses its messages. Opening the bell marks them seen. The database is upgraded on start.
- Services that fall in the same minute, such as those of a restarting server, are told in one message per destination ("40 services are not answering", with their names) and their return in one more, instead of a message each ([#13](https://github.com/karl-cta/statup/issues/13)); the bell shows them as one notice. The webhook gains a `services` list; `service` keeps naming a service alone. The database is upgraded on start.
- Each monitored service sets how long it may stay without an answer before it shows an outage, from 1 to 60 minutes ([#13](https://github.com/karl-cta/statup/issues/13)): "Declare an outage after [3] min without an answer", on the form of a new or edited service, so a critical server alerts after a minute and a printer after fifteen. Existing services keep three minutes, and the first launch uses them too. The database is upgraded on start.
- Once an incident is resolved, an editor can write its report: what happened, why, and what changes so it does not happen again. The report heads the incident's page and its side panel, the history marks the incident "Resolved · report", the feed carries it, and it is posted once to the destinations that receive incidents (webhook: `reviewed`); a later correction is not sent again. The database is upgraded on start.
- Fixed: an event's details offer "Back to …" only to those who may use it; readers, visitors and editors of a closed incident no longer see a button that only led to a refusal.

## 0.4.0, 2026-10-09

- Editors choose the order of services: Change order, on the Services page, gives each row an up and a down arrow, and the order applies wherever services are listed. Existing services keep their alphabetical order, and a new service goes last; the database is upgraded on start to keep it.
- "Forgot your password?" on the sign-in page: with a mail server set, a member receives a link that works once, for one hour, and is signed in once they choose a new password; without one, the page says to ask an administrator. The answer never tells whether an address has an account. The database is upgraded on start.
- An open incident tells how long ago its last update was posted: "last update 2h ago" under how long it has been open, on its page and in its side panel, and the status banner gives the age of the latest update ("2h ago") instead of its time, so an old message never looks current.
- Services with a problem can come first ([#11](https://github.com/karl-cta/statup/issues/11)): in Change order, on the Services page, "Put services with a problem first" lists degraded, down and under-maintenance services ahead of the others, on the dashboard and the Services page; each goes back to its place once it is fine again. Off by default.

## 0.3.1, 2026-10-08

- The browser tab icon sits on a white rounded tile, so it stays readable on a dark tab bar.
- A long service name in the Services block wraps onto a second line instead of being cut short, and the state moves below it when the column is narrow ([#10](https://github.com/karl-cta/statup/issues/10)).
- Fixed: in Safari, the "Show" title of a block's settings menu no longer sits on the menu's top border.

## 0.3.0, 2026-10-07

- Statup speaks German and Spanish, next to French and English: the language button opens the list of languages, and a member's choice is kept for their next sign-in.
- The time shows on 24 hours in French, German and Spanish, on 12 hours in English.
- `DEFAULT_LOCALE` accepts `de` and `es`.
- The database is upgraded on start so that a member's preferred language can be any of them.
- Adding a language takes its file in `locales/` and one line in the code; the contributing guide explains how.
- Switching language keeps your place on the page, and the current language is ticked in the list.
- Editors open a service's settings from a pencil at the end of its row in Services, and at the top of its side panel.
- The Services block of the dashboard shows ninety days of history when it has a row of its own, and thirty in a narrower column.
- The Services page shows each service's last ninety days under its row, with how many had an incident; a phone shows the last thirty.
- On a phone, the event list keeps the search in view and folds the other filters behind a Filters button, which counts the filters set.
- Statup posts each incident, maintenance and announcement where people already read: Microsoft Teams, Slack, Google Chat, Discord, Mattermost, a phone through ntfy, email, or any tool through a webhook. Administrators add the destinations under Settings, Notifications, choose what each one receives and in which language, and send a test before saving.
- A destination can also receive the outages the checks detect, and their end, for the team that runs the services.
- A destination that does not answer is tried again for about forty minutes, its messages in order; the Notifications page shows the last message each destination received, or why it failed.
- Email goes through your mail server, set with `SMTP_HOST`, `SMTP_SECURITY`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD` and `SMTP_FROM`; the messages of one event stay in one conversation.
- Any other tool receives a versioned JSON body, described in the self-hosting guide.
- The database is upgraded on start to keep the destinations and their messages.
- Fixed: in the dark theme, the bar under a long form no longer shows as a darker band.
- Fixed: in the banner, a word in bold or italics no longer comes apart from the punctuation after it.
- Settings opens on a strip of shortcuts to the team, the notifications, the icons, the dashboard and the version, so they show without scrolling; General follows below.

## 0.2.1, 2026-10-06

- Fixed: in Safari with the dark theme, the page no longer darkens for a moment on each new page, and the toolbar keeps its colour.
- Pages now change at once instead of fading into each other; the first launch keeps its step transitions.
- In the dark theme, the masthead takes the colour of the page, as it does in the light theme.
- Fixed: in Safari, opening the account menu no longer scrolls the page back to its top.
- In the footer, the mark and the separator line up with the text beside them.
- The footer links to the page that explains how to get notified, so visitors find it even when the Recent activity block is hidden.
- Fixed: with several services disrupted, the banner gives the latest update of each incident on its own row, on one line, instead of a single update at the bottom that named no incident.

## 0.2.0, 2026-10-05

- Statup monitors a service on its own: in its form, under Monitoring, choose Web for an address that should answer, or Port for a server, a router or a firewall by its host and port, and test it before saving; the test says why an address does not answer.
- At the first launch, a service typed in can be monitored right away, from a fold under its name, and gets a built-in icon of its kind; the suggestions no longer include Google Workspace, Sage, Confluence and SharePoint.
- After three failed checks in a row, the service shows an outage marked "detected automatically", and comes back on its own as soon as it answers; nothing is declared during a maintenance that takes it down, or when every service fails at once.
- An editor declares the incident of a detected outage in one click, from the banner or the Services page, with the service, the impact and the start already filled in.
- A detected outage of fifteen minutes or more counts in the thirty days of the service; choosing None or changing the address of a service in a false outage clears it, from its state and from its thirty days.
- The Services page shows the last latency of each monitored service, or that its last check got no answer, in place of a label.
- `MONITORING=false` turns every check off.
- The database is upgraded on start to keep the checks of the services and the outages they detect.
- The web framework, the templates, the database layer and the sign-in sessions run on their current major versions; nothing changes on screen and nobody has to sign in again.

## 0.1.3, 2026-10-04

- On a phone, the masthead tucks away while you read down the page and comes back as soon as you scroll up.
- On a phone, the menu opens over the page without moving it, its pages are rows you can tap across the whole width, and signing out is a button of its own.
- An editor who tries to change a closed event is now refused with an access denied answer (403) that says only an administrator can change it, instead of a bad request answer.
- The libraries Statup is built on are updated to their latest compatible releases, with their bug and security fixes.

## 0.1.2, 2026-10-03

- On a page open to everyone, the sign-in page leads back to the dashboard, so a visitor who opened it out of curiosity is not stuck there.
- On a phone, tapping a service or an event opens its page instead of a panel over the whole screen.
- On a phone, the masthead scrolls away with the page instead of staying pinned over it.
- On a phone, the open menu fills the screen, its clock at the foot, instead of leaving the page showing under it.
- On a phone, the icon choice of a service fits the screen: the grid takes as many columns as the width holds.
- Fixed: filtering the events list by service showed an error page.

## 0.1.1, 2026-10-02

- The Compose file runs the published image instead of building Statup: installing takes seconds, and upgrading is `docker compose pull`.
- The Compose file opens Statup to the network again, so an install on a server is reached from every workstation right away.
- The first launch speaks to whoever runs a service, for colleagues or customers: its texts no longer assume an IT team, and the choice of who can read the page explains that an open page is how you tell your customers.
- The masthead tabs show where you are more clearly: the current tab's line sits under its word and slides to the next tab as you change page, and a hovered tab draws a lighter line instead of looking current.

## 0.1.0, 2026-09-29

First public version. Services with their state and thirty days of history; incidents, maintenances and announcements with dated updates and templates; an Atom feed; reader, editor and administrator roles; a public or members-only page; French and English; light and dark themes; a single binary with an embedded SQLite database, a Docker image and a Compose file.

Since the first public commit:

- A first launch in four steps beside a live preview of the page.
- One dashboard layout for everyone, arranged on the page itself: blocks are dragged, sized in quarters, hidden, and the services and activity blocks choose what they show.
- Incidents start at the step you choose; maintenance can leave its services up; announcements read as an article; kind labels carry the impact ("Major incident") or the category.
- Administrators give a member a new temporary password from the Team page.
- Settings laid out as one row per setting; the services page names the event that holds a service in its state.
- Page transitions and a short highlight on what just arrived or changed, both off with reduced motion.
- Fixed: publishing needed two clicks in Safari; switching language right after a refused form could land on an error page; three menus kept the light theme's shadow in the dark theme; the Docker image and the release archive left out the first launch's transitions.
- Passwords chosen from now on need 12 characters with upper and lower case letters, a digit and a symbol, or 20 characters of any kind.
- The Compose file publishes Statup on this machine only until you open it, so nobody else can create the first administrator.
- Administrators see the version in Settings, and the newer one once it is published: the server asks GitHub once a day (`UPDATE_CHECK=false` turns it off).
- Security: behind a proxy, the client address is read from the one header named in `CLIENT_IP_HEADER` (the last entry of `X-Forwarded-For` by default); an IPv6 client is limited as its whole /64; a sign-in form stays valid one hour instead of seven days; wrong current passwords are limited on the profile page; a temporary password is kept nowhere in clear and expires after seven days; past 64 password checks waiting, a sign-in is turned away instead of queued.
- A Docker image for x86-64 and ARM servers, published with each version to the GitHub Container Registry.

Database: four migrations, applied on start (a maintenance without downtime flag, a single dashboard layout that keeps the members' arrangement, the expiry of temporary passwords, and the layout table without its unused user column).
