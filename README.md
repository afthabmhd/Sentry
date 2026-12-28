<div align="center">

<img src="frontend/public/sentry.svg" width="80" alt="">

<h1>SENTRY</h1>

<p>Notices when someone else is using your computer.<br>It learns how you type, move the mouse and scroll, and locks the session when that changes.</p>

<p><a href="#getting-started"><b>Get started</b></a> &nbsp;·&nbsp; <a href="#what-it-does">What it does</a> &nbsp;·&nbsp; <a href="#more-detail">More detail</a></p>

<img src="docs/carousel.svg" width="100%" alt="Slideshow of normal monitoring, a detected anomaly, the lock screen, calibration and settings">

<sub>Full size: <a href="docs/screenshots/monitoring.webp">Monitoring</a> · <a href="docs/screenshots/anomaly.webp">Anomaly</a> · <a href="docs/screenshots/lock-screen.webp">Lock screen</a> · <a href="docs/screenshots/unlock.webp">Unlock task</a> · <a href="docs/screenshots/calibration-start.webp">Calibration</a> · <a href="docs/screenshots/calibration.webp">Reading task</a> · <a href="docs/screenshots/settings.webp">Settings</a> · <a href="docs/screenshots/sign-in.webp">Sign in</a> · <a href="docs/screenshots/first-account.webp">First account</a></sub>

</div>

<br>

> [!IMPORTANT]
> **SENTRY records your input.** While you are signed in it watches the keyboard and mouse in every app, not just its own window. During calibration it saves that raw input, **including which keys you press**, unencrypted on your computer. Do not type passwords or anything private while calibrating.
>
> It is a final-year research project, not a hardened security product. Use it alongside a password, not instead of one.

## What it does

<table>
<tr>
<td width="33%" valign="top"><h3>Continuous checks</h3>Every 3 seconds of activity becomes a set of up to 12 measurements, such as key hold times, cursor movement and scroll rhythm.</td>
<td width="33%" valign="top"><h3>Your own model</h3>Isolation Forests are trained only on your sessions. Nobody else’s data is needed.</td>
<td width="33%" valign="top"><h3>Steps, not surprises</h3>Unusual behaviour raises the risk level first. It takes a run of unusual checks to lock.</td>
</tr>
<tr>
<td valign="top"><h3>Locks both layers</h3>SENTRY shows its own full-screen lock and also locks Windows.</td>
<td valign="top"><h3>Live dashboard</h3>A risk graph, a radar of your signals and a running log of every check.</td>
<td valign="top"><h3>Adjustable</h3>Set the sensitivity for mouse, typing, scrolling and backspace, choose how many signals count as an anomaly, or pause locking.</td>
</tr>
</table>

<br>

<img src="docs/banner.svg" width="100%" alt="SENTRY records 3 seconds of input, measures up to 12 signals, compares them with your model and decides: secure, risk or lock">

<br>

## Getting started

You need Python 3.11, a current Node.js LTS release and Windows for the full lock. From the project folder, set up the Python side. The app looks for this `venv` folder by name:

```bash
python -m venv venv
venv\Scripts\activate          # macOS and Linux: source venv/bin/activate
pip install -r requirements.txt
```

Then start the interface:

```bash
cd frontend
npm install
npm run dev
```

And open the desktop window from a second terminal. It starts the Python and sign-in processes for you:

```bash
cd frontend
npm run electron
```

Create an account, open **Settings** and start the guided calibration. Locking is on by default, so save your work first or pause it in **Settings**.

## More detail

<details>
<summary><b>How a check works</b></summary>
<br>

| Step | File | What happens |
|---|---|---|
| Record | `daemon.py` | pynput collects key presses, movement, clicks and scrolling in 3-second sessions |
| Measure | `cognitive_mapper.py` | Raw events become up to 12 measurements. Ones with too little activity are skipped |
| Compare | `ml_backend.py` | Isolation Forests score the session: one per signal, plus combined ones for typing, mouse, backspace and everything together |
| Decide | `auth_orchestrator.py` | The number of signals that look unusual moves the state between secure, risk and lock |

</details>

<details>
<summary><b>What it measures</b></summary>
<br>

| Code | Signal | What it captures |
|---|---|---|
| `SE` | Saccade entropy | How random the cursor's directions are |
| `KDV` | Key dwell variability | How much key hold times vary |
| `DFT` | Digram flight time | How much the gaps between keys vary |
| `HHE` | Hick-Hyman slope | How movement time grows with distance to a click |
| `PAR` | Pause-to-action ratio | How much of the session is spent pausing |
| `MJA` | Mouse jerk and acceleration | How abruptly the cursor speeds up and stops |
| `SWV` | Scroll wheel variance | Reading rhythm |
| `ECR` | Error correction rate | How often backspace and delete are used |
| `ARM` `MRC` `HRR` `SOR` | Adaptation signals | How you react to a small moving target. They need the experimental probes, which are off by default |

</details>

<details>
<summary><b>When it locks</b></summary>
<br>

Each check counts how many signals look unusual. The threshold is 3 by default and can be set from 1 to 8.

| State | Moves on when |
|---|---|
| Secure | Any unusual signal raises it to risk |
| Risk | Two checks in a row at or above the threshold lock it. So do milder ones that build up to three. Normal checks bring it back to secure |
| Lock | Finishing the unlock tasks, or two normal checks in a row, clears it |

Locking Windows uses `LockWorkStation()`. On other systems only SENTRY's own lock screen appears.

</details>

<details>
<summary><b>Calibration and training</b></summary>
<br>

Calibration is three tasks: reading, typing and clicking targets. Sessions with fewer than 3 usable signals, and duplicates, are left out.

- **25 sessions** are enough for a first, low-confidence model.
- **50 sessions** are the target for full confidence.

To train from a recording instead:

```bash
python main.py --user your_username --replay path/to/telemetry.json
```

</details>

<details>
<summary><b>What is stored, and where</b></summary>
<br>

Everything stays on your computer.

| Data | Where |
|---|---|
| Accounts | `frontend/users.db`, with bcrypt-hashed passwords |
| Raw calibration input | `input_data` in the app's data folder. Not encrypted |
| Trained models and event log | The app's data folder |

When `main.py` runs without the desktop app, raw input goes to `Documents/input data` instead. Delete these files to remove your recordings.

</details>

<details>
<summary><b>Known bugs and improvements</b></summary>
<br>

- **Bug: the Cognitive Probe System does not work.** The first probe causes an error in `frontend/main.js`, because `_deliver()` assigns a new value to a constant (`win`). Leave the setting off, as it is by default.
- **To improve:** fix the probes, so the four adaptation signals (`ARM`, `MRC`, `HRR` and `SOR`) can be measured.

</details>

<details>
<summary><b>How the code is organised</b></summary>
<br>

```
main.py                Connects the desktop app to the Python side
daemon.py              Records input
cognitive_mapper.py    Turns input into measurements
ml_backend.py          Trains and scores the models
auth_orchestrator.py   Decides between secure, risk and lock
frontend/              Electron window, React interface and sign-in server
docs/                  Research notes, specifications and reports
```

</details>

<br>

<div align="center"><sub>Built with Python, pynput, scikit-learn, Electron, React, Vite and SQLite</sub></div>
