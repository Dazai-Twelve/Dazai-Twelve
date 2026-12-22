<p align="center">
  <img src="./assets/header.svg" width="100%" alt="Rudra Verma, aka Dazai Twelve, in wobbly letters with googly eyes, above a rubber duck in sunglasses" />
</p>

<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Comic+Neue&weight=700&size=24&pause=1000&color=FFE066&center=true&vCenter=true&width=620&lines=SWE+Intern+%40+Devslane+(they+let+me+in);CEH+certified%3A+I+break+things%2C+but+legally;Taught+an+Arduino+to+keep+secrets;It+compiled+first+try.+I+am+scared.;a+little+dude+trying+to+learn+%3A3" alt="Typing intro" />
  </a>
</p>

> [!WARNING]
> **You have found the backup Rudra.** My original account, **@DazaiTwelve**, was flagged by GitHub's automated system and is in the shadow realm while a reinstatement request is under review. My older projects, such as *NNN_CVE* and *Krishi-Kavach*, are packing their tiny suitcases and moving here. Everything new spawns here too.

<p align="center">
  <a href="https://rudra-verma-portfolio.pages.dev"><img src="https://img.shields.io/badge/Portfolio-the_fancy_one-7C3AED?style=for-the-badge&logo=cloudflarepages&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/rudra-verma-dazaitwelve"><img src="https://img.shields.io/badge/LinkedIn-me_but_serious-0A66C2?style=for-the-badge" alt="LinkedIn" /></a>
  <a href="mailto:Rudraverma2612@gmail.com"><img src="https://img.shields.io/badge/Email-carrier_pigeon-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <img src="https://komarev.com/ghpvc/?username=Dazai-Twelve&style=for-the-badge&color=7C3AED&label=People+who+got+lost+here" alt="Profile views" />
</p>

---

<img height="240" align="right" alt="A football coach going Super Saiyan" src="https://github.com/Xx-Ashutosh-xX/Xx-Ashutosh-xX/blob/master/assets/1936.gif?raw=true" />

### 🧍 Who is this guy

- 🎓 **B.Tech CSE @ Bennett University** · CGPA `9.08 / 10` (the other 0.92 is lore)
- 💼 **Software Engineer Intern @ Devslane** (Nov 2025 – present), senior semicolon relocator
- 🔬 Previously: research intern @ **CIRG** · deep-tech R&D @ **Velcoris** (formerly Weber Innovations)
- 🛡️ **CEH certified** · a hacker, but the kind with paperwork. Into applied crypto, network security and embedded systems
- 📚 Learning: DSA · GANs · CISSP (three brain tabs open, one is playing music)
- 🎮 Off the clock: games, anime, light novels, romanticising hardware. *It's a NodeMCU, you wouldn't get it*

<br clear="both" />

<p align="right"><sub>☝️ actual footage of me when the tests pass</sub></p>

---

### 🧙 Character sheet

```yaml
class:         Software Goblin (Intern)
level:         9.08
building:      AI-powered apps & secure IoT pipelines
learning:      Deep Learning (CNNs, RNNs, LSTM/GRU), NLP, GANs
studying:      CISSP, DSA, and why it worked yesterday
ask_me:        applied crypto on microcontrollers, PDF parsing, React
special_move:  staring at the screen until the bug apologises
weakness:      "just one quick refactor"
```

### 🐛 My debugging process, peer reviewed by a duck

```mermaid
flowchart LR
    A[🐛 Bug appears] --> B{Did I write it?}
    B -- Yes --> C[Blame the cache]
    B -- No --> D[Run git blame]
    D --> E[It was me]
    C --> F[Add print statement]
    E --> F
    F --> G[✨ Bug vanishes]
    G --> H[Remove print statement]
    H --> A
```

---

### 🚀 Things I made on purpose

<table>
<tr>
<td width="50%" valign="top">

#### 🔐 [Ard-Node-MCU-Encryption-Algo](https://github.com/Dazai-Twelve/Ard-Node-MCU-Encryption-Algo)
**An Arduino that gossips, but only in code.**
It reads 6 sensors (DHT11, MQ gas, ultrasonic, PIR, IR), packs them into an 18-byte struct with a **Fletcher-16** checksum and encrypts it with **Speck-64/128** in counter mode. A NodeMCU wraps that in a second cipher layer, because one was not dramatic enough, and POSTs it over Wi-Fi to a **FastAPI** server that peels both layers, verifies integrity and feeds a live **React 19** dashboard.

`C++ / Arduino` `ESP8266` `FastAPI` `React` `Vite`

</td>
<td width="50%" valign="top">

#### 📄 [Adobe Hackathon: Connecting the Dots](https://github.com/Dazai-Twelve/Adobe_Hackathon_Challenges_Connecting_the_dots)
**Reads PDFs so you don't have to.** Built for Adobe India Hackathon 2025, works offline.
**1A:** extracts title + H1/H2/H3 outline using font-size distribution, layout and regex heuristics (and hope).
**1B:** ranks the sections that matter to a given *persona + job*: YAKE keywords, then a hybrid **60% MiniLM semantic / 40% TF-IDF** score with diversity filtering. CPU-only, < 1 GB models, < 60 s per doc, fully Dockerised.

`Python` `PyMuPDF` `Sentence-Transformers` `scikit-learn` `Docker`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🧒 [Age-Based Image Gateway API](https://github.com/Dazai-Twelve/Age_gender_detection_api)
**A very polite traffic cop for images.**
Detects faces with OpenCV's DNN face detector, classifies each into an age band with a Caffe CNN, returns an annotated image, and forwards images containing children to a downstream screening model on Cloud Run, rejecting adults-only images.

`Python` `FastAPI` `OpenCV DNN` `Docker` `GCP Cloud Run`

</td>
<td width="50%" valign="top">

#### 🛍️ [Devslane React Storefront](https://github.com/Dazai-Twelve/Assignment-Devslane-React)
**Window shopping, except I built the window.**
Product listing app made for the Devslane internship. Component-based catalogue (Header, Filter, ProductList, ProductDetail, Pagination) with search and sort, styled with **Tailwind CSS v4** on **React 19 + Vite**.

`React` `Tailwind CSS` `Vite` `JavaScript`

</td>
</tr>
</table>

---

### 🎒 Inventory

**Languages I can yell in**
<p>
  <img src="https://skillicons.dev/icons?i=python,cpp,c,java,ts,js,bash&theme=dark" alt="Python, C++, C, Java, TypeScript, JavaScript, Bash" />
</p>

**Things I installed once and now live with**
<p>
  <img src="https://skillicons.dev/icons?i=react,nextjs,tailwind,vite,nodejs,express,fastapi,flask,pytorch,tensorflow,opencv,mongodb,docker,gcp,vercel,cloudflare&theme=dark" alt="React, Next.js, Tailwind, Vite, Node.js, Express, FastAPI, Flask, PyTorch, TensorFlow, OpenCV, MongoDB, Docker, GCP, Vercel, Cloudflare" />
</p>

**Stuff that blinks, and stuff that snoops (with permission)**
<p>
  <img src="https://skillicons.dev/icons?i=arduino,raspberrypi,linux&theme=dark" alt="Arduino, Raspberry Pi, Linux" />
  &nbsp;
  <img src="https://img.shields.io/badge/Kali_Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white" alt="Kali Linux" />
  <img src="https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white" alt="Wireshark" />
  <img src="https://img.shields.io/badge/Burp_Suite-FF6633?style=flat-square&logo=burpsuite&logoColor=white" alt="Burp Suite" />
  <img src="https://img.shields.io/badge/OpenSSL-721412?style=flat-square&logo=openssl&logoColor=white" alt="OpenSSL" />
  <img src="https://img.shields.io/badge/CEH-Certified-black?style=flat-square&logo=eccouncil&logoColor=white" alt="CEH" />
</p>

<details>
<summary><b>🚨 FREE RAM, CLICK HERE 🚨</b></summary>
<br />

You clicked it. That is exactly how phishing works.

No RAM for you. Go turn on two-factor authentication.

*Your friendly neighbourhood CEH*

</details>

---

### 📊 Evidence that I was awake

<p align="center">
  <img height="170" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Dazai-Twelve&theme=tokyonight" alt="GitHub stats" />
  <img height="170" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=Dazai-Twelve&theme=tokyonight" alt="Repos per language" />
</p>
<p align="center">
  <img src="https://streak-stats.demolab.com/?user=Dazai-Twelve&theme=tokyonight&hide_border=true" alt="GitHub streak" />
</p>

<p align="center">
  <b>A joke I did not write and cannot be blamed for:</b><br /><br />
  <img src="https://readme-jokes.vercel.app/api?theme=tokyonight&hideBorder" alt="Dev joke" />
</p>

<p align="center">
  <img src="./assets/footer.svg" width="100%" alt="A rubber duck in sunglasses swimming away, saying bye" />
</p>
