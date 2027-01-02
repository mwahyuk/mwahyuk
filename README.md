<div align="center">

# Wahyu

**Desktop & web app builder** · Bogor, Indonesia

<a href="https://way.web.id"><img src="https://img.shields.io/badge/way.web.id-1a1b26?style=for-the-badge&logo=googlechrome&logoColor=9ece6a" alt="Website" /></a>
<a href="https://tiktok.com/@akun.mwahyuk"><img src="https://img.shields.io/badge/TikTok-1a1b26?style=for-the-badge&logo=tiktok&logoColor=f7768e" alt="TikTok" /></a>
<a href="https://instagram.com/mwahyu_kurniawan"><img src="https://img.shields.io/badge/Instagram-1a1b26?style=for-the-badge&logo=instagram&logoColor=ff9e64" alt="Instagram" /></a>
<a href="https://x.com/wahyuway_22"><img src="https://img.shields.io/badge/X-1a1b26?style=for-the-badge&logo=x&logoColor=c0caf5" alt="X" /></a>

</div>

---

## About

I build software that takes over repetitive work, from the first idea to an app people can install or open:

- **Windows apps** that write up meetings, cut long videos into clips, and keep everyday tools at the top of the screen, with an Android companion for the phone.
- **Web apps for the public**, such as a practice exam site for the civil service test and a travel video maker, with QRIS payments, admin panels, and one account that signs in to both.
- **Internal systems** for offices and small businesses: shuttle bus fees, meeting catering, bakery sales, competition judging.
- **Data tools** that document dashboards and APIs, report when a data pull fails, and reach locked-down databases safely.
- **AI where it saves typing**, such as drafting meeting minutes, picking the best moments of a video, or turning a Telegram message into a task.

I also built my own design system, so a new app can start from tested parts instead of a blank page.

At work I build and maintain data and dashboard apps for a government agency, from the database to the screens people use every day.

**Open for projects.** Tell me what takes too long today, through [way.web.id](https://way.web.id) or the links above.

---

## Apps

<table>
  <tr>
    <td width="72" align="center" valign="top">
      <a href="https://github.com/mwahyuk/renear-releases"><img src="https://raw.githubusercontent.com/mwahyuk/renear-releases/main/assets/logo.svg" width="56" height="56" alt="Renear logo" /></a>
    </td>
    <td valign="top">
      <a href="https://github.com/mwahyuk/renear-releases"><b>Renear</b></a><br />
      Records meetings (microphone and Zoom/Teams audio at once), transcribes them automatically, then drafts minutes or reports into Word and PDF using your office templates. Includes search across every meeting, calendar invite import, backup, and sync between computers. Renear Pro and extra transcription hours can be bought in the app with QRIS.<br />
      <sub>Tauri · Rust · Svelte · Cloudflare Workers</sub>
    </td>
  </tr>
  <tr>
    <td width="72" align="center" valign="top">
      <a href="https://github.com/mwahyuk/renclip-releases"><img src="https://raw.githubusercontent.com/mwahyuk/renclip-releases/main/assets/logo.svg" width="56" height="56" alt="RenClip logo" /></a>
    </td>
    <td valign="top">
      <a href="https://github.com/mwahyuk/renclip-releases"><b>RenClip</b></a><br />
      Turns long videos (YouTube, Twitch, Google Drive or your own files) into vertical clips for TikTok, Shorts and Reels. AI ranks the best moments, then the clips are rendered on your own graphics card with word-by-word captions and the speaker's face kept in frame.<br />
      <sub>Tauri · React · Python · FastAPI · FFmpeg · Built on <a href="https://github.com/galihjuansaputra/cheat-clip-pro">Cheat Clip PRO</a> by Galih Prastya Juansaputra</sub>
    </td>
  </tr>
  <tr>
    <td width="72" align="center" valign="top">
      <a href="https://github.com/mwahyuk/renisland-releases"><img src="https://raw.githubusercontent.com/mwahyuk/renisland-releases/main/assets/logo/renisland-icon.svg" width="56" height="56" alt="RenIsland logo" /></a>
    </td>
    <td valign="top">
      <a href="https://github.com/mwahyuk/renisland-releases"><b>RenIsland</b></a><br />
      Puts a dynamic island at the top of the Windows screen, with music, timers, notifications and 40 tools to choose from. An optional top bar and dock can replace the Windows taskbar, and a live wallpaper puts widgets on the desktop. Its Android app, Ren Link, brings an island to the phone and shares notifications, text and files with the PC. Free and open source (GPL-3.0).<br />
      <sub>Tauri · Rust · React · Built on <a href="https://github.com/andrealo20/crest">Crest</a> by Andrea Loroni</sub>
    </td>
  </tr>
  <tr>
    <td width="72" align="center" valign="top">
      <a href="https://tryout.way.web.id"><img src="./assets/rentryout.svg" width="56" height="56" alt="RenTryout logo" /></a>
    </td>
    <td valign="top">
      <a href="https://tryout.way.web.id"><b>RenTryout</b></a><br />
      Practice exams for the Indonesian civil service test (SKD CPNS), with more than 7,777 questions in 100 packages. Has a full timed simulation, practice by subject, and a study mode with explanations. Answers are kept when the connection drops, and it can be installed on a phone. In Indonesian.<br />
      <sub>SvelteKit · Cloudflare Workers · D1</sub>
    </td>
  </tr>
  <tr>
    <td width="72" align="center" valign="top">
      <a href="https://rentrip.way.web.id"><img src="./assets/rentrip.svg" width="56" height="56" alt="RenTrip logo" /></a>
    </td>
    <td valign="top">
      <a href="https://rentrip.way.web.id"><b>RenTrip</b></a><br />
      Turns a Google Maps Timeline export into a cinematic travel video: routes drawn over satellite, street, light or night maps, a running distance counter, music and sound effects. The video is made in the browser, so the location file is never uploaded, and home and office are hidden before anything is drawn. In Indonesian.<br />
      <sub>JavaScript · MapLibre GL · WebCodecs · Cloudflare Workers · Neon Postgres</sub>
    </td>
  </tr>
</table>

---

## Private and work projects

The code for these is private, so they are described here, with a link to some of them.

| Project | What it does | Built with |
| --- | --- | --- |
| **BCC (Badan POM Command Center)** | Portal and dashboard hub of Badan POM. I took over the production code and am modernizing it: upgraded to Laravel 13 and PHP 8.4, moved the screens to Vue 3 with Inertia, tightened security across the app, and rebuilt the dashboard viewer so Tableau dashboards are embedded through trusted tickets and fit the screen. | Laravel · PHP · Vue · Inertia · MySQL · Docker · Tableau |
| **RenDatos** | Documentation hub for a data team: Tableau dashboards, APIs and WebGIS layers linked to the Apache NiFi flows that feed them. Logs every data pull, reports failures to Telegram, and keeps a data element catalog with Excel import and export. One search (Ctrl+K) covers everything in it. | Go · Svelte · Inertia · Docker |
| **Data Dictionary Generator** | Builds a data element standard (data dictionary) from uploaded spreadsheets and CSV files. Runs fully offline with a local LLM and RAG; every AI draft has to be reviewed by a person before it becomes final. Exports to CSV, Excel and PDF. | Python · FastAPI · React · Ollama · ChromaDB |
| **Story Tale** | Validation and judging app for a data storytelling competition, with separate roles for validators, judges and the organizer. | Next.js · Supabase |
| **NiFi Secure Path** | Lets Apache NiFi read databases that only accept connections from their own server, without opening a new port on it. Traffic goes through one gateway with mutual TLS. Comes with installers, runbooks and a management app. | frp · mTLS · Docker · Shell · Svelte |
| **RenUI Design System** | A design system for the Ren app family: 107 components that work the same in Svelte, React and plain HTML, with light and dark palettes and 96 written UI rules. An MCP server lets AI coding agents find components and check their pages. | Astro · Svelte · React · Cloudflare |
| **RenID** | One account for the Ren apps over OpenID Connect, with Google, email or a passkey. Accounts with a password must also have a passkey, an authenticator app or an email code. Comes with a portal of connected apps and a list of signed-in devices. Live in RenTrip and RenTryout. [Visit](https://id.way.web.id) | Better Auth · Cloudflare Workers · Neon Postgres |
| **RenCharset** | Windows desktop studio for 3D animal characters: twelve species shaped live with sliders, dressed from a wardrobe of 82 pieces, posed or animated, and exported as GLB, PNG, GIF or MP4. Works offline. | Electron · React · Three.js · SQLite |
| **CDI Styles** | Design system package that themes the INA Digital Design System components for BPOM CDI, so internal Vue apps share one look. | Vue 3 · Tailwind CSS v4 |
| **Bis Jemputan** | Office shuttle bus manager: buses, pick-up points and times, weekly ride choices, monthly fees and cash book. Sign-in with passkeys and two-factor codes. | React · Express · SQLite |
| **Konsumsi Rapat** | Records meeting catering per employee and enforces the rule of one meal or snack of each kind per person per day. | React · Express · SQLite |
| **Way Assistant** | My personal AI assistant on Telegram, with a web dashboard. Turns text, voice notes and photos into tasks, calendar events, expenses and notes, sorts saved links by topic, and moves on to the next AI provider when one fails. | React · TanStack Start · Supabase · Cloudflare Workers |
| **WayDrive** | File delivery and media streaming gateway that stores files on Telegram, used by Way Assistant. | Go · Vercel |
| **Way Health** | Zepp OS mini app for the Amazfit Active 2 that syncs heart rate, SpO2, sleep and activity data to Way Assistant every hour. Comes with four watch faces. | Zepp OS |
| **WayGen QR** | QR code studio with live preview, custom frames and colors, dynamic codes and scan analytics. [Try it](https://waygen-qr.vercel.app) | React · TanStack Start · Supabase |
| **Bimbel CERDAS** | Website for a tutoring and English course center in Cibinong, in Indonesian and English, with an admin panel for its content. [Visit](https://bimbel-cerdas-sooty.vercel.app) | React · Vite · Firebase |
| **Chodae** | Digital wedding invitations with an invitation builder, guest list, RSVP and guest messages, plus an admin panel. An earlier project, not in active development. | React · Vite · Supabase |

---

## Open projects

| Project | What it does |
| --- | --- |
| [Ritme Penyelamat](https://github.com/mwahyuk/ritme-penyelamat) | CPR chest-compression rhythm trainer that runs in the browser, offline. Built for the IBM AI Builders Challenge. |
| [Roti Dampit ERP](https://github.com/mwahyuk/rotidampit) | Operations system for a small bakery: point of sale, warehouse, production and reports, with role-based access. [Try it](https://rotidampit.vercel.app) |
| [Kiddo Games](https://github.com/mwahyuk/kids-games) | Nine learning games for children aged 4–6, installable on a tablet and playable offline. |
| [CDI Vue Starter](https://github.com/mwahyuk/cdi-vue-starter) | Vue 3 + Tailwind v4 starter template with INA Digital Design System components themed for BPOM CDI. |
| [DataBot Analyst](https://github.com/mwahyuk/databot-analyst-public) | Data analysis chatbot: questions asked in Indonesian are answered with charts, summary cards and tables. |

---

## Stack

<div align="center">
  <img src="./stack/icons.svg" alt="TypeScript, Svelte, Vue, React, Rust, Tauri, Python, PHP, Laravel, Cloudflare, Supabase, Tailwind CSS, Vite, Node.js, SQLite, PostgreSQL" />
</div>
