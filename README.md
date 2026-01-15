

# GitTale
### Turn your commit logs into epic stories.
</div>

GitTale is a story-driven visualization tool for GitHub repositories. It transforms boring commit history into a readable, gamified narrative timeline with RPG-style elements, achievements, and unique collectibles.

## ✨ Key Features

- **📖 Story-Driven Timeline**: Commits are transformed into "Quest Cards" with AI-inspired narratives based on the type of change (Features, Fixes, Refactors, etc.).
- **🎫 Commit Tickets**: Generate and download detailed "tickets" for individual commits, complete with XP gained and mana costs.
- **🛂 Repo Passports**: Mint a unique "Union of Open Source" passport for any repository. Choose from multiple designs including **Cyberpunk**, **Vintage**, and **Futuristic**.
- **🏆 Achievements & Aura**: Unlock achievements based on repository stats and discover the project's "Aura" (Visionary, Battle Hardened, Scholarly, etc.).
- **📊 Hall of Heroes**: An analytics dashboard highlighting the "Guild Master" (top contributor), rising stars, and the "Elite Squad."
- **⚡ Tech Stack & Rhythm**: Visualize the technology distribution and the "Activity Rhythm" (Early Bird, Night Owl, etc.) of the codebase.
- **🌓 Neo-Brutalist UI**: A bold, responsive design with full dark mode support.

## 🚀 Run Locally

**Prerequisites:** Node.js (v18+)

1. **Clone the repository**
2. **Install dependencies:**
   ```bash
   npm install
   ```
3. **Set up environment variables:**
   Create a `.env` file in the root and add your Gemini API key (optional for enhanced narratives):
   ```env
   GEMINI_API_KEY=your_key_here
   ```
4. **Run the app:**
   ```bash
   npm run dev
   ```
5. **API Limits**: To bypass GitHub's public rate limits (60 requests/hr), you can add a Personal Access Token directly in the app's settings (Key icon).

## 🛠️ Built With

- **React 19** - UI Framework
- **Vite** - Build Tool
- **Tailwind CSS** - Styling
- **Lucide React** - Iconography
- **html2canvas** - Image Generation
- **React Router 6** - Navigation
