# 🌌 Cosmic Nexus

**Your Gateway to the Universe** — a space platform that brings together astronomy news, celestial object explainers, NASA's Astronomy Picture of the Day, and an AI space assistant, all in one place.

**Live demo:** https://cosmic-nexus-one.vercel.app/

> Built by [Abishek Xavier A](https://github.com/AbishekAnand15) · Student project combining AI and astronomy

![React](https://img.shields.io/badge/Frontend-React-61DAFB.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)
![NASA API](https://img.shields.io/badge/Data-NASA%20APOD%20API-orange.svg)

---

## 🔭 What is Cosmic Nexus?

Cosmic Nexus is a one-stop hub for staying up to date with space and astronomy — aggregating the latest news from multiple sources, explaining celestial objects in plain language, and showcasing NASA's daily Astronomy Picture of the Day (APOD). It also includes **CosmosAI**, a conversational assistant (powered by NVIDIA NIM) that answers space and astronomy questions directly on the site.

Built as a way to make space science more approachable — for curious learners, students, and anyone who wants their daily dose of the cosmos without digging through a dozen different sites.

---

## ✨ Features

- 📰 **Aggregated space news** — pulls the latest astronomy and spaceflight news from multiple sources (NASA, ESA, SpaceX, and more) into a single feed
- 🌠 **Astronomy Picture of the Day** — NASA's APOD, fetched daily via NASA's public API, with the accompanying explanation
- 📚 **Celestial object explainers** — plain-language descriptions of planets, stars, nebulae, and other astronomical objects
- 🤖 **CosmosAI assistant** — an AI-powered chat assistant (running on NVIDIA NIM) for asking space and astronomy questions in natural language
- 🎨 **Clean, space-themed interface** designed to make browsing astronomy content enjoyable

---

## 🛠️ Tech Stack

- **Frontend:** React
- **AI Assistant:** NVIDIA NIM (CosmosAI)
- **Data Sources:** NASA APOD API, aggregated space news sources
- **Deployment:** Vercel

*(Update this section with your exact backend/API layer, e.g. Node.js/Express for news aggregation, and any additional APIs you're pulling from.)*

---

## 🚀 Running Locally

```bash
# Clone the repo
git clone https://github.com/AbishekAnand15/cosmic-nexus.git
cd cosmic-nexus

# Install dependencies
npm install

# Add your API keys
cp .env.example .env
# NASA_API_KEY=your_key_here (get one free at https://api.nasa.gov)
# NVIDIA_NIM_API_KEY=your_key_here

# Run the dev server
npm run dev
```

*(Adjust commands, env variable names, and folder structure to match your actual repo.)*

---

## 🔑 Environment Variables

| Variable | Description |
|---|---|
| `NASA_API_KEY` | Free API key from [api.nasa.gov](https://api.nasa.gov) for APOD data |
| `NVIDIA_NIM_API_KEY` | Key for the NVIDIA NIM endpoint powering CosmosAI |
| *(add news API keys here)* | e.g. NewsAPI, GNews, or whichever source(s) you aggregate from |

---

## 📌 Roadmap

- [ ] Add more celestial object categories
- [ ] Historical APOD browsing/search
- [ ] Personalized news filtering by topic (missions, exoplanets, etc.)
- [ ] Save/bookmark favorite articles and images

*(Feel free to adjust this list to reflect your actual plans.)*

---

## 📧 Contact

**Abishek Xavier A**
B.Tech Artificial Intelligence & Data Science, Saveetha Engineering College
📧 abishekxaviera@gmail.com · [LinkedIn](https://www.linkedin.com/in/abishek-xavier-a-249b16256) · [GitHub](https://github.com/AbishekAnand15)

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

*Data provided by NASA's public APIs. Not affiliated with or endorsed by NASA.*
