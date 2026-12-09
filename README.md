<div align="center">

<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&amp;height=220&amp;color=0:211A35,100:7855B5&amp;text=Pixel%20Chatbot&amp;fontSize=52&amp;fontColor=F3E8FF&amp;animation=fadeIn&amp;fontAlignY=38&amp;desc=Small%20Bot.%20Big%20Ideas.&amp;descAlignY=62"/>
<img width="100%" alt="Pixel Chatbot — Small Bot. Big Ideas." src="https://capsule-render.vercel.app/api?type=waving&amp;height=220&amp;color=0:EDE9FE,100:C4B5FD&amp;text=Pixel%20Chatbot&amp;fontSize=52&amp;fontColor=4C1D95&amp;animation=fadeIn&amp;fontAlignY=38&amp;desc=Small%20Bot.%20Big%20Ideas.&amp;descAlignY=62"/>
</picture>

<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;size=20&amp;color=D8B4FE&amp;center=true&amp;vCenter=true&amp;width=600&amp;lines=Hello%2C+I+am+Pixel!;Interactive+Chat+Experience;Exploring+Conversational+Interfaces"/>
<img alt="Hello, I am Pixel! Exploring conversational interfaces." src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;size=20&amp;color=5B21B6&amp;center=true&amp;vCenter=true&amp;width=600&amp;lines=Hello%2C+I+am+Pixel!;Interactive+Chat+Experience;Exploring+Conversational+Interfaces"/>
</picture>

![HTML](https://img.shields.io/badge/HTML5-5B21B6?style=for-the-badge&logo=html5&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-6D28D9?style=for-the-badge&logo=tailwindcss&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-6941A5?style=for-the-badge&logo=javascript&logoColor=white)

![Status](https://img.shields.io/badge/Status-In_Development-7C3AED?style=flat-square)
![Logic](https://img.shields.io/badge/Logic-Rule_Based-5B21B6?style=flat-square)

*Developed by Wafaa Obaid*

</div>

---

## ✦ Meet Pixel

Pixel is a lightweight, browser-based chatbot prototype built to explore conversational interfaces, frontend development and interactive message handling. Its current response engine uses predefined keyword-based rules rather than an AI model or external language model API.

## ✦ Interface Preview

<div align="center">

<img src="starter/screenshots/chatbot-screenshot.png" alt="Pixel chatbot interface screenshot" width="420"/>

*Existing project interface*

</div>

## ✦ Core Features

| Feature | Description |
| --- | --- |
| 💬 Interactive conversation | Dynamic user and bot message bubbles |
| ⚡ Message handling | Send using the button or Enter key |
| 🧩 Rule-based responses | Case-insensitive keyword matching and fallback reply |
| ⏳ Simulated response delay | Bot replies after approximately 500 ms |
| 📱 Responsive interface | Tailwind CSS layout for different screen sizes |
| 🛡️ Plain-text rendering | Messages inserted using textContent rather than HTML |

## ✦ How Pixel Works

```mermaid
flowchart TD
    A[User enters message] --> B[Trim and validate input]
    B --> C[Display user message]
    C --> D[Wait 500 ms]
    D --> E{Keyword match?}
    E -->|Yes| F[Predefined reply]
    E -->|No| G[Fallback reply]
    F --> H[Display bot message]
    G --> H
```

### Example conversation

| You | Pixel |
| --- | --- |
| hello | Hi ! how can I help you today? |
| how are you | I am good, thank you for asking! |
| bye | Goodbye, have a great day |
| An unmatched message | I'm still learning! Can you rephrase that? |

## ✦ Technical Toolkit

- **HTML5:** interface structure
- **Tailwind CSS:** responsive styling via CDN
- **Vanilla JavaScript:** event handling, DOM manipulation and response logic

## ✦ Project Structure

```text
.
├── README.md
└── starter/
    ├── index.html
    ├── CSS/
    │   └── style.css
    ├── JS/
    │   └── script.js
    ├── images/
    │   └── rob.jpg
    └── screenshots/
        └── chatbot-screenshot.png
```

## ✦ Getting Started

```bash
git clone https://github.com/WafaaObaid/pixel-chatbot.git
cd pixel-chatbot
```

Open `starter/index.html` in a modern browser, or use a local development server. No backend or package installation is required. An internet connection is needed for the CDN-hosted styling and external scripts.

## ✦ Future Roadmap

- [ ] Expand and refine response rules
- [ ] Improve accessibility and chat interface details
- [ ] Explore conversation history and context management
- [ ] Explore optional integration with an LLM API

These are proposed future enhancements, not implemented features.

## ✦ Skills Demonstrated

`Frontend Development` · `DOM Manipulation` · `Event Handling` · `Responsive Design` · `Conversational UI`

---

<div align="center">

## ✦ Author

**Wafaa Obaid**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-6D28D9?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/wafaa-obaid/)
[![Portfolio](https://img.shields.io/badge/Portfolio-6941A5?style=for-the-badge)](https://wafaaobaid.github.io/portfolio/)
[![GitHub](https://img.shields.io/badge/GitHub-4C1D95?style=for-the-badge&logo=github&logoColor=white)](https://github.com/WafaaObaid)

*Every intelligent interaction begins with a conversation.*

<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&amp;color=0:211A35,100:7855B5&amp;height=90&amp;section=footer"/>
<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:EDE9FE,100:A78BFA&amp;height=90&amp;section=footer"/>
</picture>

</div>
