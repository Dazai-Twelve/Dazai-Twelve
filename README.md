<picture><source media="(prefers-color-scheme: light)" srcset="./assets/light/hero.svg"><img src="./assets/dark/hero.svg" width="100%" alt="Dazai Twelve, aka Rudra. The first eleven did not compile."></picture>

<p>
  <a href="https://rudra-verma-portfolio.pages.dev"><picture><source media="(prefers-color-scheme: light)" srcset="./assets/light/btn-portfolio.svg"><img src="./assets/dark/btn-portfolio.svg" height="44" alt="See the portfolio"></picture></a>
  <a href="https://www.linkedin.com/in/rudra-verma-dazaitwelve"><picture><source media="(prefers-color-scheme: light)" srcset="./assets/light/btn-linkedin.svg"><img src="./assets/dark/btn-linkedin.svg" height="44" alt="LinkedIn (me, but serious)"></picture></a>
  <a href="mailto:Rudraverma2612@gmail.com"><picture><source media="(prefers-color-scheme: light)" srcset="./assets/light/btn-email.svg"><img src="./assets/dark/btn-email.svg" height="44" alt="Email me"></picture></a>
</p>

> [!NOTE]
> **You have found the backup Rudra.** My original account, **@DazaiTwelve**, was flagged by GitHub's automated system and is in the shadow realm while a reinstatement request is under review. My older projects, such as *NNN_CVE* and *Krishi-Kavach*, are packing their tiny suitcases and moving here. Everything new spawns here too.

<h3><picture><source media="(prefers-color-scheme: light)" srcset="./assets/light/h-about.svg"><img src="./assets/dark/h-about.svg" width="100%" alt="01. About: I break things, with paperwork."></picture></h3>

<img height="230" align="right" alt="A football coach going Super Saiyan" src="https://github.com/Xx-Ashutosh-xX/Xx-Ashutosh-xX/blob/master/assets/1936.gif?raw=true" />

Computer Science undergrad at **Bennett University** and **Software Engineer Intern at Devslane** since November 2025.

I'm a **Certified Ethical Hacker**, which is a hacker with a receipt. I like applied crypto, network security, embedded systems, and finding out why it worked yesterday.

Currently feeding my brain DSA, GANs and CISSP. It has asked for a break.

Off the clock: games, anime, light novels and romanticising hardware. *It's a NodeMCU, you wouldn't get it.*

<sub>That's me on the right when the tests pass.</sub>

<br clear="both" />

<h3><picture><source media="(prefers-color-scheme: light)" srcset="./assets/light/h-work.svg"><img src="./assets/dark/h-work.svg" width="100%" alt="02. Experience: where I've worked."></picture></h3>

<picture><source media="(prefers-color-scheme: light)" srcset="./assets/light/experience.svg"><img src="./assets/dark/experience.svg" width="100%" alt="Timing board. P1 Devslane, Software Engineer Intern, now. P2 Velcoris, Senior Associate, Business Research, Sep to Nov 2025. P3 CIRG, Undergraduate Research Intern, May to Aug 2025. P4 Sleep, retired on lap 1."></picture>

<h3><picture><source media="(prefers-color-scheme: light)" srcset="./assets/light/h-projects.svg"><img src="./assets/dark/h-projects.svg" width="100%" alt="03. Projects: case files."></picture></h3>

<p>
  <a href="https://github.com/Dazai-Twelve/Ard-Node-MCU-Encryption-Algo"><picture><source media="(prefers-color-scheme: light)" srcset="./assets/light/case-01.svg"><img src="./assets/dark/case-01.svg" width="50%" alt="Case 01, Ard-Node encryption: an Arduino that gossips, but only in code."></picture></a><a href="https://github.com/Dazai-Twelve/Adobe_Hackathon_Challenges_Connecting_the_dots"><picture><source media="(prefers-color-scheme: light)" srcset="./assets/light/case-02.svg"><img src="./assets/dark/case-02.svg" width="50%" alt="Case 02, Adobe Hackathon: reads PDFs so you don't have to."></picture></a>
  <a href="https://github.com/Dazai-Twelve/Age_gender_detection_api"><picture><source media="(prefers-color-scheme: light)" srcset="./assets/light/case-03.svg"><img src="./assets/dark/case-03.svg" width="50%" alt="Case 03, Age Gateway API: a very polite traffic cop for images."></picture></a><a href="https://github.com/Dazai-Twelve/Assignment-Devslane-React"><picture><source media="(prefers-color-scheme: light)" srcset="./assets/light/case-04.svg"><img src="./assets/dark/case-04.svg" width="50%" alt="Case 04, React storefront: window shopping, but I built the window."></picture></a>
</p>

<details>
<summary><b>The serious version, for people with a hiring budget</b></summary>
<br />

**[Ard-Node-MCU-Encryption-Algo](https://github.com/Dazai-Twelve/Ard-Node-MCU-Encryption-Algo)**: two-layer encrypted IoT telemetry, end to end. An Arduino reads 6 sensors (DHT11, MQ gas, ultrasonic, PIR, IR), packs them into an 18-byte struct with a Fletcher-16 checksum and encrypts it with Speck-64/128 in counter mode. A NodeMCU wraps that in a second cipher layer and POSTs it over Wi-Fi to a FastAPI server that peels both layers, verifies integrity and feeds a live React 19 dashboard.

**[Adobe Hackathon: Connecting the Dots](https://github.com/Dazai-Twelve/Adobe_Hackathon_Challenges_Connecting_the_dots)**: offline PDF intelligence for Adobe India Hackathon 2025. Part 1A extracts the title and H1/H2/H3 outline using font-size distribution, layout and regex heuristics. Part 1B ranks the sections that matter to a given persona and job: YAKE keywords, then a hybrid 60% MiniLM semantic / 40% TF-IDF score with diversity filtering. CPU-only, under 1 GB of models, under 60 s per document, fully Dockerised.

**[Age-Based Image Gateway API](https://github.com/Dazai-Twelve/Age_gender_detection_api)**: a FastAPI gateway that routes images by detected age. It detects faces with OpenCV's DNN face detector, classifies each into an age band with a Caffe CNN, returns an annotated image, and forwards images containing children to a downstream screening model on Cloud Run, rejecting adults-only images.

**[Devslane React Storefront](https://github.com/Dazai-Twelve/Assignment-Devslane-React)**: a product listing app built for the Devslane internship. Component-based catalogue (Header, Filter, ProductList, ProductDetail, Pagination) with search and sort, styled with Tailwind CSS v4 on React 19 + Vite.

</details>

<h3><picture><source media="(prefers-color-scheme: light)" srcset="./assets/light/h-skills.svg"><img src="./assets/dark/h-skills.svg" width="100%" alt="04. Skills: the toolkit, slightly haunted."></picture></h3>

<picture><source media="(prefers-color-scheme: light)" srcset="./assets/light/toolkit.svg"><img src="./assets/dark/toolkit.svg" width="100%" alt="Languages: Python, TypeScript, JavaScript, C++, Java, C, Bash. Security: Metasploit, Nmap, Burp Suite, Wireshark, OpenSSL, John the Ripper, Cuckoo Sandbox, MITRE ATT&amp;CK. ML and data: PyTorch, TensorFlow, Keras, scikit-learn, OpenCV, Vision Transformers, NLP, RAG and LLM APIs, LLM evals, Pandas. Web: React, Next.js, Redux Toolkit, Tailwind, Node, Express, Django, FastAPI, Flask, PostgreSQL, pgvector, MongoDB, Redis, Celery, Stripe. Cloud: Docker, Kubernetes, Google Cloud, Vercel, Cloudflare, GitHub, Bitbucket. Hardware: Arduino, ESP8266, Raspberry Pi, Linux."></picture>

<h3><picture><source media="(prefers-color-scheme: light)" srcset="./assets/light/h-shell.svg"><img src="./assets/dark/h-shell.svg" width="100%" alt="05. Live shell: how I debug."></picture></h3>

<picture><source media="(prefers-color-scheme: light)" srcset="./assets/light/shell.svg"><img src="./assets/dark/shell.svg" width="100%" alt="Terminal. git blame bug.py: it was me, it is always me. sudo sleep 8h: rudra is not in the sudoers file, this incident will be reported. python fix.py: it works, nobody touch anything."></picture>

<details>
<summary><b>🚨 FREE RAM, CLICK HERE 🚨</b></summary>
<br />

You clicked it. That is exactly how phishing works.

No RAM for you. Go turn on two-factor authentication.

</details>

<br />

<picture><source media="(prefers-color-scheme: light)" srcset="./assets/light/footer.svg"><img src="./assets/dark/footer.svg" width="100%" alt="That was the whole website. Go drink some water. The cat is still asleep."></picture>
