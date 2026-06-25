# ORB — AI-Powered Finance, Secured

> The trust layer between humans, AI agents, and blockchains.

## 🚀 Live Site

Deployed via GitHub Pages: `https://yourusername.github.io/orb`

## 📁 Structure

```
orb/
├── index.html      # Full site — single self-contained file
└── README.md
```

## 🛠 Deploy to GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to **Deploy from branch → main → / (root)**
4. Your site will be live at `https://yourusername.github.io/orb`

## 🌐 Deploy to Porkbun Static Hosting

1. Download `index.html`
2. Connect via FTP (FileZilla) to your Porkbun hosting
3. Upload `index.html` into the `public_html` folder
4. Visit your domain — done

## 🎨 Tech Stack

- Pure HTML / CSS / JavaScript — zero dependencies, zero build step
- [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P) — pixel display font (Google Fonts CDN)
- [Share Tech Mono](https://fonts.google.com/specimen/Share+Tech+Mono) — terminal body font (Google Fonts CDN)
- Matrix rain canvas animation (vanilla JS)
- Glitch text reveal on page load (vanilla JS)
- Scroll-triggered fade-in (Intersection Observer API)

## ✏️ Customisation

All content is in `index.html`. Key sections to update:

| Section | Search for |
|---|---|
| Nav & hero logo | `<img src="data:image/png` |
| Hero headline | `OWN YOUR MONEY` |
| Stats bar numbers | `class="stat-num"` |
| Feature cards | `class="feature-card"` |
| Alpha signals | `class="signal-card"` |
| Earn / APY rates | `class="earn-apy"` |
| Fees table | `class="fees-table"` |
| Footer links | `class="footer-links"` |

## 📄 License

© 2026 Orb. All rights reserved.
