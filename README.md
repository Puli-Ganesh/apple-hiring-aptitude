# Independent Technical Aptitude Assessment Portal

A static Vue 3 + Vite application. It includes 60 original multiple-choice questions: 10 English Grammar, 20 Aptitude, and 30 Technical (software engineering and AI). The duration is 120 minutes. The interface uses the supplied assessment logo, system typography, a light neutral palette, blue action controls, responsive cards, and a lightweight CSS countdown progress ring.

## Run locally

Install Node.js 22.12+ or a current supported LTS release.

```bash
npm ci
npm run dev
```

Open the localhost URL printed by Vite. Camera and microphone permission works on localhost and HTTPS.

## Deploy to Vercel

1. Extract this ZIP into a folder and upload the extracted files to a Git repository.
2. In Vercel, import that repository as a new project.
3. Choose the Vite framework preset. The included vercel.json specifies npm run build and dist.
4. Deploy, open the generated HTTPS URL, and check the flow in a supported desktop browser before sharing it.

No environment variables, API credentials, database, or server are required. Do not add the separately supplied answer key to the public repository/deployment.

## Behaviour

- Candidate enters details and acknowledges the local-only privacy notice.
- The browser asks for permission to access both the camera and microphone; a local, muted preview is shown. No media is recorded or transmitted.
- The candidate clicks Start, which requests fullscreen and starts the 120-minute countdown. Fullscreen can be exited by the candidate, and the portal offers a return button. Some browsers/devices, notably those without Fullscreen API support, require a supported desktop browser.
- Every answer option is selectable. Responses can be changed, cleared, or flagged for review. Any question can be opened via the navigator.
- Submission or timeout ends the session and releases device access. All entered details and selections are then cleared. The completion screen shows the session status.
- No backend or storage is used: there is no server-side scoring, tracking, remote monitoring, or submission collection. Refreshing or closing the page loses progress. The portal is not a secure remote proctoring system.
- This project is independently branded. It is not affiliated with or endorsed by any employer. Do not represent this project as any company's official hiring assessment.

For genuine recruitment, obtain authorization and implement an appropriate secure backend, retention/privacy policy, lawful consent, and validated scoring before collecting or evaluating real candidate data.
