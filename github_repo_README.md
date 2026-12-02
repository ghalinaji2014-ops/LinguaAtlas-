# 🌍 LinguaAtlas — World Countries & Language Explorer

![LinguaAtlas Banner](assets/banner.png)

**LinguaAtlas** is an interactive, zero-dependency single-page web application for exploring **20 countries across 6 continents**, learning essential travel phrases with **native text-to-speech pronunciation**, practicing with **3D flashcards and quizzes**, and earning **Explorer XP & Badges**.

---

## ✨ Features

- **20 Diverse Countries & Cultures**: Explore landmarks, cultural etiquette, capitals, currencies, and local highlights across Africa, Asia, Europe, North America, South America, and Oceania.
- **Interactive Audio Phrasebook**: Listen to native pronunciations using the browser's Web Speech API, view phonetic transcriptions, and track learned phrases.
- **3D Flip Flashcards & Cultural Quizzes**: Reinforce vocabulary and test your knowledge to earn XP and unlock 6 Explorer Passport badges.
- **8 Interface Languages (with full RTL support)**: Switch the entire UI between English, Arabic (العربية), French, Spanish, German, Portuguese, Hindi, and Chinese.
- **AI Local Phrase Translator**: Translate custom travel phrases with phonetic guides and cultural etiquette tips.
- **100% Static & GitHub Pages Ready**: Built as a single self-contained `index.html` file with Tailwind CSS and Font Awesome—no build tools or backend required.

![Features Preview](assets/features-preview.png)

---

## 🚀 How to Host on GitHub Pages

1. Create a new repository on [GitHub](https://github.com/new) (e.g., `lingua-atlas`).
2. Upload all files from this folder (`index.html`, `README.md`, and the `assets/` folder) to the root of your repository.
3. Go to **Settings → Pages** in your GitHub repository.
4. Under **Build and deployment → Branch**, select `main` and `/ (root)`, then click **Save**.
5. Your live website will be published at `https://<your-username>.github.io/lingua-atlas/`.

---

## 🛠️ Technologies Used

- **HTML5 & Vanilla JavaScript (ES6+)**
- **Tailwind CSS (CDN)**
- **Font Awesome 6**
- **Web Speech API (`speechSynthesis`)**
- **LocalStorage** for saving XP, explored countries, and badges
