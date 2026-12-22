# Benedict Amadeus Sandro

Full-stack developer from Tangerang, Indonesia. I recently finished my Informatics degree at Universitas Multimedia Nusantara (GPA 3.63) and spent most of 2026 interning at Kompas.com, building games and tools for Kompas Play.

I like backend work the most: game logic the server can trust, rate limiting, CSRF protection, parameterized queries, and moving old MD5 password hashes over to bcrypt. My thesis was on the AI side. I trained 2D U-Net models to segment prostate zones on MRI and built a web app around them.

I also teach coding (HTML, CSS, JavaScript, MySQL, Python) to high school students through UMN's Continuing Education Department.

Right now I'm looking for backend, full-stack or junior AI/ML roles, on-site in Jabodetabek or remote.

[Portfolio](https://amadeus-day.vercel.app) · [LinkedIn](https://www.linkedin.com/in/benedictamadeussandro) · [Email](mailto:benedictsandro@gmail.com)

## Things I've built

### Prostate MRI Segmentation (undergraduate thesis)
2D U-Net models for prostate zone segmentation on T2-weighted MRI, evaluated with Dice, IoU and HD95 on independent test sets. The web app handles NIfTI files, ensemble inference with test-time augmentation, segmentation overlays, 3D reconstruction and volume measurement.

[Live demo](https://webapp-zona-prostat.vercel.app/) · [Code](https://github.com/amadeussandro/prostate-mri-segmentation-thesis)

### Word Connect and Rakit Kata (Kompas.com)
Two word puzzle games I built from scratch for Kompas Play. Vanilla JavaScript on the front, CodeIgniter 3 and MySQL behind a REST API, with server-side answer checking, leaderboards and guest/member access.

Word Connect: [play](https://play.kompas.com/games/wordconnect) · [code](https://github.com/amadeussandro/wordconnect)  
Rakit Kata: [play](https://play.kompas.com/games/rakitkata) · [code](https://github.com/amadeussandro/rakitkata)

### Crozword CMS and Berita Kuis (Kompas.com)
For Crozword I worked on the CMS: an AI-assisted clue generator, automatic numbering and validation, PNG board extraction and the publishing flow. For Berita Kuis I built the quiz gameplay, timer and scoring, progress that survives a refresh, answer review, monthly leaderboards and result sharing. Both are live in the Kompas.com app.

[Kompas Play](https://play.kompas.com)

### DeepBin (Deep Learning course, group project)
Classifies waste into seven material types. We collected and cleaned our own dataset, compared several models (EfficientNetB0 did best at 77.5% test accuracy) and run it in the browser with ONNX Runtime Web.

[Live demo](https://deepbin-waste-classification.vercel.app/) · [Code](https://github.com/amadeussandro/IS794-WASTE-FilBen)

### TableTalk (group project)
Reads restaurant reviews in Indonesian and English and scores sentiment for food, service, ambience and price. I handled the deployment.

[Live demo](https://tabletalk-group3.vercel.app/) · [Code](https://github.com/amadeussandro/Table-Talk)

### BlogDeus
My personal site: portfolio, blog, photos and a journal, with my own CMS behind it. Next.js, NestJS, Prisma and PostgreSQL.

[amadeus-day.vercel.app](https://amadeus-day.vercel.app)

### Risti Salon and Sanggar Risti (client work)
A wedding services site and a rental catalog of 38+ traditional costumes, both with WhatsApp booking.

[Risti Salon](https://risti-salon.vercel.app/) · [Sanggar Risti](https://risti-salon.vercel.app/sanggar/)

## Experience

**Kompas.com**, Jakarta (internship, Jan – Oct 2026)
- Software Engineer, Aug – Oct 2026: built Geser Angka (2048), Rakit Kata and Word Connect end to end, plus leaderboards, access control, server-side validation, Web Push notifications, database migrations and shareable score cards. Also hardened the backend with CSRF protection, rate limiting and a password-hashing migration.
- Full-Stack Developer, Jan – Jul 2026: worked on Berita Kuis and Crozword. Turned Figma designs into responsive pages, wired up the REST APIs, and improved the CMS and the quiz publishing workflow.

**Extracurricular coding teacher**, SMA Santa Ursula BSD and Sekolah Harapan Bangsa Modernhill (part-time, Aug 2025 – Jul 2026)

**Teaching Talent**, UMN Continuing Education Department (Aug 2025 – Jul 2026)

**Digital marketing intern**, PT. Tiga Pilar Utama Karya Sentosa (Apr – Jun 2022)

## Education

- **Universitas Multimedia Nusantara**, Bachelor's in Informatics, 2023 – 2026, GPA 3.63
- **SMK Negeri 1 Kota Tangerang**, Multimedia, 2020 – 2023

## Certifications

- IT Specialist – Software Development, Pearson (2026)
- TOEIC 925: Listening 430, Reading 495 (2026)
- HCIA-AI V3.5 and HCIA-openGauss V1.0, Huawei ICT Academy (2025)
- Certificate of Competence – Multimedia, KKNI Level II, BNSP (2023)

## Tools I use

- Languages: JavaScript, TypeScript, PHP, Python, Kotlin, Java, C, SQL
- Web: CodeIgniter 3, NestJS, Next.js, React, Tailwind, Prisma
- ML: PyTorch, TensorFlow/Keras, ONNX Runtime Web, Streamlit
- Data and tooling: MySQL, PostgreSQL, Docker, Git, Vercel, Android Studio, Figma

## Coursework

The `LAB_WEEK_*` repos are my weekly Android labs in Kotlin, from Week 2 to Week 13. `DeepLearning-Week6` is a Deep Learning assignment.
