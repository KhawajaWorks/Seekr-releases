# Using Seekr

Seekr finds jobs, ranks each one against your profile, and edits your own resume PDF for the jobs worth applying to. It also drafts outreach, interview prep and application answers. Everything runs on your computer, and **nothing is sent or submitted for you**: you copy, edit and send everything yourself.

## 1. Install

### Windows

1. Download `Seekr_*_x64-setup.exe` from [Releases](../../../releases) and run it.
2. If Windows says "Windows protected your PC", click **More info**, then **Run anyway**. The installer is unsigned.
3. Open **Seekr** from the Start menu. Your data stays in `%APPDATA%\app.seekr.desktop\` and survives upgrades. To upgrade, run the newer installer over the old one.

### macOS

Seekr for macOS needs a Mac with Apple silicon (M1 or newer) and macOS 15 (Sequoia) or later.

1. Download `Seekr_*_aarch64.dmg` from [Releases](../../../releases), open it and drag **Seekr** into **Applications**.
2. Open Seekr from Applications. The app is not notarized by Apple, so macOS says "“Seekr” Not Opened". Click **Done**, not **Move to Trash**.
3. Open **System Settings → Privacy & Security**, scroll down to **Security**, and click **Open Anyway** next to the message about Seekr. Confirm in the windows that follow: click **Open Anyway** again and enter an administrator's password or use Touch ID. macOS asks once for each version you install.
4. Your data stays in `~/Library/Application Support/app.seekr.desktop/` and survives upgrades. To upgrade, quit Seekr and drag the newer version into Applications, replacing the old copy, then repeat steps 2 and 3.

### Runtime pack (Windows and macOS)

On first run, click **Install** in the banner at the bottom of the window, and **Restart** if it asks. Seekr then downloads its runtime pack (a few hundred MB: semantic search libraries, an embedding model and a browser). You do not need to download it by hand.

## 2. First-run setup

The first launch opens a setup checklist. You can reopen it, and the guided tour, from the gear menu at the top right.

| Step | What to do | Required |
| --- | --- | --- |
| Master Resume | Upload your resume as a PDF (Profile page). It builds your profile, and every tailored resume is an edit of this file with the same layout. A resume in another format cannot be used. | Yes |
| AI provider | Settings → Global Default. Pick a subscription (Claude or Codex, through their CLI) or paste an API key (for example a free Groq or Gemini key). | Yes |
| What you are looking for | Target role, location and work type. These decide which searches run and how jobs are ranked. | Yes |
| Job sources | Settings → Discovery. Turn off boards that never fit you. All sources are free and need no account. | No |
| First jobs | Run a scan, or paste a job you found elsewhere. | No |

**Current location** (Settings → Discovery) is where you live now. Scoring uses it next to your target countries, and it answers "Where do you live now?" in forms and outreach. **Use my time zone** only fills in a starting city, locally.

### Using a Claude or Codex subscription

Install the CLI (for example `npm install -g @anthropic-ai/claude-code`), sign in to it, then choose **Claude · sub** in Settings → Global Default. Restart Seekr after installing a CLI so it sees the new `PATH`. No API key is needed.

## 3. Find jobs

Use **Scan** at the top to search every enabled source. Seekr can also scan by itself while it is open: turn on **Scan automatically** in Settings → Discovery. Scans limit how many jobs get an AI score. You can also use:

- **Add job**: paste a posting you found elsewhere.
- **Companies** and **Job portals**: sources and company career pages Seekr watches.

## 4. Work the pipeline

The sidebar lanes show where each job stands:

| Lane | Holds |
| --- | --- |
| All | Open jobs still to act on |
| Hot | Strong signal (80+) or strong fit (85+) |
| New | Found in the last 48 hours |
| Shortlisted | Strong fit, nothing prepared yet |
| Ready | A tailored resume exists, so you can apply today |
| Applied | Jobs you applied to, including interviewing and accepted |
| Discarded | Discarded, expired and rejected jobs |
| Explore | Jobs from general boards that failed the quality filter, often for missing visa or relocation signals. Worth browsing by hand |
| Deleted | Jobs you removed; similar jobs then score lower |

Each card shows who scored it (AI or keywords) and why: must-haves met, sponsorship, relocation and freshness. Fit and sponsorship are kept separate. If a strong keyword-only match is marked **Needs AI check**, use **Score these with AI**.

## 5. Prepare an application

Open a job, then ask Seekr for any of these. They run in the background, so you can leave the view; progress shows in the top-bar **Background work** menu, where any task can be cancelled.

- **Tailored resume**: your PDF with reworded passages. Facts are checked against your resume, and a failure is shown, never hidden. Cover letters are written only when you ask.
- **Application answers**: drafted from your resume and your **Answer Bank** (visa need, salary, notice period). A fact found in neither is left blank. They appear in a copy panel: you paste them into the form yourself.
- **Outreach**: messages for people at the company, with LinkedIn links. LinkedIn is never fetched.
- **Interview prep**.
- **Ask about this job**: free questions, with the history kept.

## 6. Track it

Mark a job **Applied** yourself. Seekr sets a follow-up 7 days out. The dashboard's **Follow up** panel offers Snooze 7d, and after 21 days without a reply, closing the job as rejected.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| Blank window (Windows) | Install the WebView2 runtime from Microsoft, then reopen Seekr. |
| "“Seekr” Not Opened" or "Apple could not verify" (macOS) | Use **Open Anyway** in System Settings → Privacy & Security, as in Install step 3. |
| "Seekr is damaged and can't be opened" (macOS) | The download was corrupted or changed. Delete it, download the `.dmg` again and compare its SHA-256 with the release notes (`shasum -a 256 Seekr_*.dmg` in Terminal). |
| A CLI provider shows "not installed" | Restart Seekr so it picks up the new `PATH`. |
| Tailoring says it needs a resume | Upload your Master Resume as an editable PDF. |
| Settings will not save | Wait for the stored settings to finish loading first. |
