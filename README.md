# QuietTrace: Privacy-Preserving Telemetry

An interactive simulator demonstrating how software applications can collect error diagnostics **without** compromising user privacy.

## 🚀 Live Demo
[Click here to view the live app](https://arshansiddiqui347.github.io/quiettrace/)

## 🧠 The Problem
Traditional error monitoring tools (like Sentry or Crashlytics) collect raw user data (IP addresses, User IDs, session tokens) to help developers debug crashes. If the database is breached, this sensitive user data is exposed.

## 🛡️ The Solution: Local Differential Privacy
QuietTrace solves this by moving the privacy protection to the **client-side** (the user's device). 
1. **Data Minimization:** The SDK filters out all Personally Identifiable Information (PII) before transmission.
2. **Laplace Mechanism:** The SDK adds mathematically calibrated Laplacian noise to the error counts.
3. **Privacy Budget (ε):** The server tracks the privacy budget. Once the budget is exhausted, no more queries can be run, preventing attackers from averaging out the noise over multiple requests.

## 🛠️ Tech Stack
- **Vanilla JavaScript** (Cryptographically secure random number generation via `crypto.getRandomValues`)
- **CSS3** (Liquid Glassmorphism, Aurora Mesh Backgrounds, Physics-based Jelly Animations)
- **GitHub Pages** for hosting
