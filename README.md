<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7f1d1d,100:ef4444&height=180&section=header&text=Manas%20Turlapati&fontSize=46&fontColor=ffffff&fontAlignY=40&desc=Software%20Engineer%20%C2%B7%20Interested%20in%20AI-Integrated%20Projects&descAlignY=58&descSize=16&descColor=fde8e8&animation=fadeIn" width="100%"/>

<p>
  <a href="https://linkedin.com/in/manasturlapati"><img src="https://img.shields.io/badge/LinkedIn-b91c1c?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:manasturlapati@gmail.com"><img src="https://img.shields.io/badge/Email-dc2626?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://github.com/Manas-Turlapati"><img src="https://img.shields.io/badge/GitHub-991b1b?style=for-the-badge&logo=github&logoColor=white" /></a>
  <a href="https://leetcode.com/u/manasturlapati/"><img src="https://img.shields.io/badge/LeetCode-7f1d1d?style=for-the-badge&logo=leetcode&logoColor=white" /></a>
</p>

<sub>Computer Science & Engineering (Cyber Physical Systems) · VIT Chennai · Class of 2028</sub>

<br><br>

<img src="https://user-images.githubusercontent.com/74038190/212749447-bfb7e725-6987-49d9-ae85-2015e3e7cc41.gif" width="450">

<br>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=800&color=DC2626&center=true&vCenter=true&width=650&lines=const+ProblemSolving+%3D+%7B+name%3A+%22Manas%22+%7D%3B;building+scalable+systems+that+just+work;interested+in+AI-integrated+projects;solving+DSA+problems+daily+on+LeetCode;console.log(%22Let's+build+something+great%22)%3B" alt="Typing SVG" />

</div>

<br>

## Profile

Computer Science undergraduate at VIT Chennai (**GPA 8.94/10**) and a software engineer at heart — someone who cares about how systems are designed, not just what they do. Experienced in building and deploying full-stack, real-time, and AI-integrated applications using React, Node.js, MongoDB, PostgreSQL, Redis, Socket.io, and WebRTC, with a particular interest in AI-integrated projects. Solid grounding in data structures and algorithms, sharpened through consistent, daily LeetCode practice. Currently preparing for placements at product-based companies, with a focus on building scalable systems and writing clean, maintainable code.

<br>

## Featured Projects

<table>
<tr>
<td width="100%">

### 📹 PeerConnect: Real-Time Video Conferencing

<img src="https://img.shields.io/badge/React-991b1b?style=flat-square&logo=react&logoColor=white" /> <img src="https://img.shields.io/badge/Node.js-991b1b?style=flat-square&logo=nodedotjs&logoColor=white" /> <img src="https://img.shields.io/badge/Express-991b1b?style=flat-square&logo=express&logoColor=white" /> <img src="https://img.shields.io/badge/MongoDB-991b1b?style=flat-square&logo=mongodb&logoColor=white" /> <img src="https://img.shields.io/badge/Socket.io-991b1b?style=flat-square&logo=socketdotio&logoColor=white" /> <img src="https://img.shields.io/badge/WebRTC-991b1b?style=flat-square&logo=webrtc&logoColor=white" /> <img src="https://img.shields.io/badge/STUN%2FTURN-991b1b?style=flat-square" />

**[Live Demo →](https://peer-connect-live-conferencing.vercel.app/)**

A peer-to-peer video conferencing app built on **WebRTC**, with **Socket.io** handling signaling, room management, and in-call chat.

- Implemented the WebRTC signaling flow (offer/answer/ICE candidate exchange) over Socket.io to establish direct peer connections between participants
- Configured **STUN and TURN servers** so calls connect reliably across restrictive NATs and firewalls
- Built in-call chat, room ID sharing, and meeting history, and handled media device permissions and socket/peer connection lifecycle cleanup using React `useRef` patterns

</td>
</tr>
<tr>
<td width="100%">

### 🗣️ Conversational AI Application with Voice Transcription

<img src="https://img.shields.io/badge/React-991b1b?style=flat-square&logo=react&logoColor=white" /> <img src="https://img.shields.io/badge/Node.js-991b1b?style=flat-square&logo=nodedotjs&logoColor=white" /> <img src="https://img.shields.io/badge/Express-991b1b?style=flat-square&logo=express&logoColor=white" /> <img src="https://img.shields.io/badge/MongoDB-991b1b?style=flat-square&logo=mongodb&logoColor=white" /> <img src="https://img.shields.io/badge/JWT-991b1b?style=flat-square&logo=jsonwebtokens&logoColor=white" /> <img src="https://img.shields.io/badge/Groq%20API-991b1b?style=flat-square" /> <img src="https://img.shields.io/badge/Cloudinary-991b1b?style=flat-square&logo=cloudinary&logoColor=white" />

**[Live Demo →](https://victor-gpt-smoky.vercel.app/)**

A full-stack AI chat application powered by Meta's **LLaMA3-70B** via the Groq inference API, supporting persistent multi-thread conversation history stored in MongoDB.

- Integrated OpenAI **Whisper**-based voice transcription via `react-media-recorder` and Multer, achieving sub-2-second transcription latency
- Implemented stateless **JWT authentication** with secure token validation middleware across full CRUD operations on chat threads and messages
- Deployed a decoupled architecture — React on Vercel, Express REST API on Render — and resolved stale closure bugs and a MongoDB subdocument `_id` injection issue that broke the Groq API payload schema

</td>
</tr>
<tr>
<td width="100%">

### 🏘️ Rental Marketplace with Geolocation-Based Listings

<img src="https://img.shields.io/badge/Node.js-991b1b?style=flat-square&logo=nodedotjs&logoColor=white" /> <img src="https://img.shields.io/badge/Express-991b1b?style=flat-square&logo=express&logoColor=white" /> <img src="https://img.shields.io/badge/MongoDB-991b1b?style=flat-square&logo=mongodb&logoColor=white" /> <img src="https://img.shields.io/badge/EJS-991b1b?style=flat-square" /> <img src="https://img.shields.io/badge/Passport.js-991b1b?style=flat-square&logo=passport&logoColor=white" /> <img src="https://img.shields.io/badge/Leaflet.js-991b1b?style=flat-square&logo=leaflet&logoColor=white" />

**[Live Demo →](https://airbnbclone-manas.onrender.com/)**

An Airbnb-inspired rental listing platform built on **MVC architecture**, supporting property creation, image uploads, geolocation-based maps, and a user review system.

- Integrated Cloudinary with Multer middleware for multipart form data handling
- Implemented **Passport.js** session-based authentication with role-based access control for hosts and guests
- Built interactive map rendering via **Leaflet.js** with geocoded listing coordinates, and enforced server-side data integrity using Joi schema validation across all input forms

</td>
</tr>
</table>

<!-- Add new projects above in the same format as you build them -->

<br>

<div align="center">
<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">
</div>

## 🛠️ Tech Arsenal

<div align="center">

**🎨 Frontend Magic**

<img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black" /> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" /> <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" /> <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" /> <img src="https://img.shields.io/badge/EJS-B4CA65?style=for-the-badge&logoColor=black" />

<br><br>

**⚙️ Backend Power**

<img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" /> <img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white" /> <img src="https://img.shields.io/badge/REST%20APIs-FF6C37?style=for-the-badge&logoColor=white" /> <img src="https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" /> <img src="https://img.shields.io/badge/Passport.js-34E27A?style=for-the-badge&logo=passport&logoColor=white" />

<br><br>

**📡 Real-Time & Networking**

<img src="https://img.shields.io/badge/Socket.io-010101?style=for-the-badge&logo=socketdotio&logoColor=white" /> <img src="https://img.shields.io/badge/WebRTC-333333?style=for-the-badge&logo=webrtc&logoColor=white" /> <img src="https://img.shields.io/badge/STUN%2FTURN-b91c1c?style=for-the-badge" />

<br><br>

**🗄️ Databases & Caching**

<sub>**Relational**</sub><br>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />

<sub>**Non-Relational**</sub><br>
<img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white" />

<sub>**In-Memory / Caching**</sub><br>
<img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" />

<br><br>

**☁️ Cloud & Mapping**

<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" /> <img src="https://img.shields.io/badge/Cloudinary-3448C5?style=for-the-badge&logo=cloudinary&logoColor=white" /> <img src="https://img.shields.io/badge/Leaflet.js-199900?style=for-the-badge&logo=leaflet&logoColor=white" />

<br><br>

**💻 Languages & Tools**

<img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" /> <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" /> <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" /> <img src="https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black" /> <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" /> <img src="https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white" /> <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" />

<br><br>

<img src="https://skillicons.dev/icons?i=java,py,c,cpp,js,html,css,react,nodejs,express,postgres,mongodb,redis,git,github,docker,linux,postman&theme=light" />

</div>

<br>

<div align="center">
<img src="https://user-images.githubusercontent.com/74038190/212284100-561aa473-3905-4a80-b561-0d28506553ee.gif" width="100%">
</div>

<table>
<tr><td><strong>Core CS</strong></td><td>Data Structures & Algorithms · OOP · DBMS · Operating Systems · Computer Networks</td></tr>
<tr><td><strong>Real-Time</strong></td><td>WebRTC · Socket.io · STUN/TURN · Signaling · Peer-to-Peer Networking</td></tr>
<tr><td><strong>Databases & Caching</strong></td><td><strong>Relational:</strong> PostgreSQL &nbsp;|&nbsp; <strong>Non-Relational:</strong> MongoDB &nbsp;|&nbsp; <strong>In-Memory:</strong> Redis (Caching, Pub/Sub, Streams, Persistence)</td></tr>
<tr><td><strong>Cloud & Tools</strong></td><td>Git · GitHub · Docker · Linux · Postman · Cloudinary · Thunder Client</td></tr>
</table>

<br>

## LeetCode Progress

<div align="center">

**[View Full Profile →](https://leetcode.com/u/manasturlapati/)**

<br><br>

<img src="https://leetcard.jacoblin.cool/manasturlapati?theme=dark&font=baloo2" width="500" />

<br>

<sub>Updates automatically as new problems are solved</sub>

<br>

Consistent, daily problem-solving — reflected in back-to-back LeetCode streak badges:

<table>
<tr>
<td align="center" width="150">
<img src="https://assets.leetcode.com/static_assets/others/100_1080_1080.png" width="90" /><br>
<sub><strong>100 Days Badge</strong><br>2026</sub>
</td>
<td align="center" width="150">
<img src="https://assets.leetcode.com/static_assets/others/50_1080_1080.png" width="90" /><br>
<sub><strong>50 Days Badge</strong><br>2026</sub>
</td>
<td align="center" width="150">
<img src="https://assets.leetcode.com/static_assets/others/lg2550.png" width="90" /><br>
<sub><strong>50 Days Badge</strong><br>2025</sub>
</td>
</tr>
</table>

</div>

<br>

## Certifications

- **Full Stack Web Development (Sigma)** — Apna College — [View Certificate →](https://drive.google.com/file/d/1NE9vJTvnavINwLZecM3dhGaSa5Ycg_Ra/view)
- **Full Stack Development** — Skill Craft Technology — [View Certificate →](https://drive.google.com/file/d/1_KN-sfNDnBCr6HVB2PBRRyioNr6beitb/view?usp=sharing)
- **Java (Basic)** — HackerRank — [View Certificate →](https://drive.google.com/file/d/1SW4vJmLH-kdYorgDk4NG7sKuMJIbuHg3/view?usp=sharing)

<br>

## GitHub Analytics

<div align="center">

<img src="https://raw.githubusercontent.com/Manas-Turlapati/Manas-Turlapati/output/github-contribution-grid-snake.svg" width="100%" alt="Snake animation" />

<br><br>

<img src="https://streak-stats.demolab.com/?user=Manas-Turlapati&theme=dark&hide_border=true&background=0d1117&ring=ef4444&fire=ef4444&currStreakLabel=ef4444&sideLabels=c9d1d9&currStreakNum=c9d1d9&sideNums=c9d1d9&dates=8b949e" />

<br>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=Manas-Turlapati&theme=react-dark&hide_border=true&color=c9d1d9&line=ef4444&point=ef4444&area=true&area_color=ef4444" width="100%"/>

</div>

<br>

## Currently Focused On

Interview and system-design preparation for product-based company placements, alongside continued work on scalable systems, real-time applications, and AI-integrated projects.

<br>

## Open to

`Full-time opportunities` &nbsp;·&nbsp; `Open-source collaboration` &nbsp;·&nbsp; `Freelance work`

<br>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:ef4444,100:7f1d1d&height=100&section=footer" width="100%"/>

<div align="center">
<sub><a href="https://linkedin.com/in/manasturlapati">LinkedIn</a> · <a href="mailto:manasturlapati@gmail.com">Email</a> · <a href="https://github.com/Manas-Turlapati">GitHub</a> · <a href="https://leetcode.com/u/manasturlapati/">LeetCode</a></sub>
</div>
