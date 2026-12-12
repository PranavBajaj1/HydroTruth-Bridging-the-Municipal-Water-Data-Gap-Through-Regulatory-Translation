# HydroTruth — Honest Water Quality Intelligence

HydroTruth is a web-based water quality information dashboard designed to help the public understand drinking-water quality data in a clear and transparent way.

The project focuses on explaining water quality indicators and compliance information without presenting periodic testing data as if it were live, real-time sensor readings.

## Features

- **Location search:** Enter a ZIP code or city to view a water quality dashboard.
- **Water quality overview:** View utility information, reported water quality indicators, and compliance-related details.
- **Historical and educational context:** Understand water quality information and the limitations of periodic testing.
- **Data transparency:** Explains why certain contaminants cannot be represented as minute-by-minute readings from ordinary tap sensors.
- **AI water assistant:** Ask questions about drinking-water contaminants, EPA terminology, dashboard information, and practical next steps.
- **Preset scenarios:** Load the example locations provided in the dashboard.

> **Important:** Some dashboard values or location scenarios may be simulated for demonstration. They should not be treated as an official water-quality determination. The dashboard does not provide real-time contaminant sensor readings.

## Technology Stack

- **Frontend:** HTML, CSS, JavaScript
- **Styling:** Tailwind CSS (loaded through CDN)
- **Charts:** Chart.js (loaded through CDN)
- **Icons:** Lucide (loaded through CDN)
- **Backend:** Node.js
- **AI integration:** Anthropic SDK
- **Deployment configuration:** Netlify

## Project Structure

```text
HYDROTRUTH/
├── netlify/
│   └── server/
│       └── index.mjs       # AI assistant API handler
├── public/
│   └── index.html          # Main dashboard frontend
├── netlify.toml            # Netlify build configuration
├── package.json            # Project metadata and dependencies
├── package-lock.json       # Locked dependency versions
├── .gitignore
└── README.md
```

## Requirements

- Node.js **24 or later** (as specified in `package.json`)
- npm
- An Anthropic API key to use the AI assistant
- A Netlify account if deploying through Netlify

## Run Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/YOUR-USERNAME/HydroTruth.git
   ```

2. Move into the project folder:

   ```bash
   cd HydroTruth
   ```

3. Install dependencies:

   ```bash
   npm install
   ```

4. Configure the Anthropic API key as an environment variable:

   **Windows PowerShell**
   ```powershell
   $env:ANTHROPIC_API_KEY="your-anthropic-api-key"
   ```

   **macOS / Linux**
   ```bash
   export ANTHROPIC_API_KEY="your-anthropic-api-key"
   ```

5. Run the project using the Netlify development environment:

   ```bash
   npx netlify dev
   ```

   Open the local URL printed in the terminal. The Netlify development environment is needed for the `/api/ask` server endpoint; opening `public/index.html` directly will not provide the backend AI endpoint.

## Deploy on Netlify

1. Push this project to a GitHub repository.
2. In Netlify, choose **Add new project → Import an existing project**.
3. Connect GitHub and select the HydroTruth repository.
4. Use the project root as the base directory.
5. Set the publish directory to `public`.
6. Add an environment variable in the Netlify site settings:
   - Key: `ANTHROPIC_API_KEY`
   - Value: your Anthropic API key
7. Deploy the site.

The repository's `netlify.toml` specifies `public` as the publish directory. Confirm that the Netlify deployment recognizes the server handler under `netlify/server/`. If the `/api/ask` endpoint is not detected by the selected Netlify runtime, configure the server route according to the current Netlify server-functions setup before deployment.

## AI Assistant

The backend endpoint is:

```text
POST /api/ask
```

It accepts a conversation message list and optional dashboard context, then streams a response from the Anthropic API.

The backend reads the API key from the `ANTHROPIC_API_KEY` environment variable. **Never place your API key in `public/index.html`, commit it to GitHub, or share it in a public repository.**

The assistant is intended for general educational information. It is not a substitute for a healthcare professional, water utility, or regulator.

## Important Notes

- The frontend loads Tailwind CSS, Chart.js, Lucide icons, and Google Fonts from external CDNs, so those resources require an internet connection.
- Location presets and demo values should be independently verified before being used for public or regulatory decisions.
- Do not describe periodic compliance records as real-time measurements.
- Keep API credentials in environment variables or your hosting provider's secret settings.

## Future Improvements

Possible areas for future development include:
- Connecting verified, authoritative water-quality datasets.
- Improving data-source attribution and update timestamps.
- Expanding location coverage and accessibility.
- Adding automated tests and deployment checks.

## License

No license file is currently included. Unless a license is added, the repository does not explicitly grant permission for others to reuse, modify, or distribute the project.

---

**HydroTruth — Honest Water Quality Intelligence**
