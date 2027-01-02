# MoodJu

<p align="center">
  <img src="images/app_logo.PNG" alt="MoodJu Logo" width="220" />
</p>

### An AI-Powered System for Pre-Counseling Emotional Preparation and Virtual Companionship

> **Demo Video:** [Watch the Group 5 MengWuHui Walkthrough](https://drive.google.com/file/d/1DNNuJyEgZix7wZWui3Y52nyu9qmJmjrH/view?usp=sharing)

> *"Catching the feelings left unspoken."*
>
> **MoodJu** is a gamified pre-counseling emotion tracking and virtual pet companion mobile application powered by Cognitive Behavioral Therapy (CBT), VAD (Valence-Arousal-Dominance) sentiment analysis, and hybrid LLMs—designed to help young adults organize their emotions and prepare for their first therapy session.

---

## 1. Project Background and Research Motivation

### 1.1 Youth Mental Distress and the Help-Seeking Gap

In modern society, students and young adults frequently face overlapping pressures from academics, interpersonal relationships, and future career uncertainty. According to large-scale surveys by the John Tung Foundation and the Taiwan Counseling Psychologist Union (2024):

* **1 in 5 university students (18.7%)** and **1 in 7 high school/vocational students (13.3%)** in Taiwan exhibit significant depressive or anxiety tendencies.
* However, **only 1 in 10** actively seek professional help.
* **75%** of students report being unwilling or unsure how to discuss their struggles with their parents.
* Over **40%** of university students fear stigma, believing that seeking counseling will label them as "having a problem."

From a clinical perspective, anxiety and depression typically require **over a year** of continuous therapy for meaningful improvement. Yet research indicates that **30%–40%** of clients feel their first session was "unhelpful" or "fell short of expectations" (Chen et al., 2021; Lambert, 2013), and Taiwan's National Health Insurance (NHI) data shows that **32.42%** of patients discontinue treatment after fewer than three visits.

### 1.2 The "Ice-Breaking Dilemma" of First-Time Counseling

Through preliminary interviews with licensed counseling psychologists and individuals with therapy experience, we identified that the **first counseling session** is often the hardest step to cross:

* **For Clients:** Unfamiliarity breeds nervousness, stigma, resistance, and difficulty articulating chaotic feelings ("not knowing where to start").
* **For Psychologists:** Limited session time makes it difficult to build trust and uncover core issues quickly.

As a result, much of the first session is spent breaking the ice and circling around surface topics. Just as the conversation approaches core issues, time runs out—leaving clients exhausted, uncertain whether therapy works, and reluctant to return.

### 1.3 Pain Points of Existing Mental Health Apps

Although over 10,000 mental health apps exist on the App Store (with dozens popular in Taiwan), they suffer from functional fragmentation and high attrition (studies show **74%** of health app users drop off within 10 sessions):

* **Mood Diaries** *(e.g., EMMO, Daylio, Day One, Tangerine, Stoic, Moodnotes)*: Visually appealing and convenient for quick logging, but lack deep psychological frameworks and systematic analysis.
* **AI Chatbots** *(e.g., Replika, Wysa)*: Offer immediate companionship and stress relief, but conversational responses do not always adhere to clinical psychological theories.
* **Psychological Practice Tools** *(e.g., Calm, Moodpath, Breathwrk, Clarymind)*: Scientifically structured, but require high self-discipline and lack engaging incentives for unmotivated beginners prior to counseling.

---

## 2. System Positioning, Target Audience & Core Philosophy

**MoodJu** is uniquely positioned as an **"Emotion Organization and Preparation Tool Before Your First Counseling Session."**

* **Target Audience:** Students, adolescents, and young adults navigating academic pressure, interpersonal relationships, and future direction—individuals with high counseling needs who lack prior therapy experience.
* **Core Philosophy:** MoodJu is **not** a clinical diagnostic tool and does not replace professional psychologists. Grounded in **Cognitive Behavioral Therapy (CBT)**, **Acceptance and Commitment Therapy (ACT)**, and **Automatic Thoughts** theory, MoodJu transforms scattered daily emotions, events, and stressors into structured, quantifiable insights that are *"clear for the user to articulate and easy for the psychologist to understand."*

---

## 3. Core Features & Interactive Walkthrough

MoodJu is built around three pillars: **AI Emotion Analysis**, **Gamified Virtual Pet Nurturing**, and the **Automated Counseling Prep Card**.

### 3.1 Virtual Room & Interactive Furniture

Upon first launch, users complete an interactive onboarding quiz and meet their virtual pet companion (e.g., *Mina*, an orange tabby cat) inside a cozy, customizable virtual room. Every piece of furniture in the room is interactive and linked to a dedicated mental wellness module:

<div align="center">
  <table width="100%">
    <tr>
      <th width="65%" align="center">Room Environment</th>
      <th width="35%" align="center">In-App Main Screen</th>
    </tr>
    <tr>
      <td align="center"><img src="images/Room_Background.PNG" alt="Room Background" height="380" /></td>
      <td align="center"><img src="images/Main_Page.jpg" alt="In-App Main Screen" height="380" /></td>
    </tr>
  </table>
</div>

<br/>

| Interactive Furniture | Feature Module | Functional Details |
| :---: | :--- | :--- |
| <img src="images/Bed.PNG" alt="Bed" width="120" /> | **Bed $\rightarrow$ Mini-Task Spin Wheel** | Provides low-barrier daily micro-actions (e.g., *stretch for 3 minutes, look at the sky for 1 minute, message a friend or family member, take 10 deep breaths*) to gently build behavioral activation and daily momentum. |
| <img src="images/Desk.png" alt="Desk" width="120" /> | **Desk / Table $\rightarrow$ Meditation & Breathing** | Guided breathing and mindfulness timer supporting **Box Breathing** (4-4-4-4), **4-7-8 Breathing**, and **Focus Timer** modes (customizable from 3 to 20 minutes), while tracking total completed sessions and minutes. |
| <img src="images/Shelf.PNG" alt="Bookshelf" height="120" /> | **Bookshelf $\rightarrow$ Mood Library** | Houses curated psychological articles (e.g., peer pressure, study fatigue, sleep relaxation, self-compassion) and interactive **CBT/ACT guided exercises** (such as the 3-step *"Psychological Windbreak"* reflection). |

#### Interactive Wellness Module Previews

<div align="center">
  <table width="100%">
    <tr>
      <th width="25%" align="center">Mini-Task Spin Wheel</th>
      <th width="25%" align="center">Meditation & Breathing</th>
      <th width="25%" align="center">Mood Library</th>
      <th width="25%" align="center">Guided CBT/ACT Exercise</th>
    </tr>
    <tr>
      <td align="center"><img src="images/Spin_Wheel.jpg" alt="Mini-Task Spin Wheel" height="420" /></td>
      <td align="center"><img src="images/Meditation.jpg" alt="Meditation & Breathing" height="420" /></td>
      <td align="center"><img src="images/Mood_Library.jpg" alt="Mood Library" height="420" /></td>
      <td align="center"><img src="images/Mood_Library_Case_Practice.png" alt="Guided CBT/ACT Exercise" height="420" /></td>
    </tr>
  </table>
</div>

### 3.2 Gamified Virtual Pet Nurturing

To solve the low retention rate of traditional mood trackers, MoodJu turns emotion logging into caring for a virtual companion—**"Your emotions are your pet's food."**

* **Onboarding & Pet Status:** New users answer a brief personality quiz to meet and name their companion. Writing diaries, completing reflections, and finishing daily quests grant experience points (XP) to level up the pet and increase **Satiety** and **Intimacy**. The pet reacts emotionally (happy when cared for, sad or nudging the user when neglected).
* **Original Character Design & Animations:** Our team designed the pet IP and hand-crafted interactive animations for feeding, petting, and resting.

<div align="center">
  <table width="100%">
    <tr>
      <th width="33%" align="center">Character Concept Art</th>
      <th width="33%" align="center">Feeding Animation</th>
      <th width="33%" align="center">Petting Animation</th>
    </tr>
    <tr>
      <td align="center"><img src="images/concept_art.png" alt="Character Concept Art" height="220" /></td>
      <td align="center"><img src="images/eating_animation.gif" alt="Feeding Animation" height="220" /></td>
      <td align="center"><img src="images/petting_animation.gif" alt="Petting Animation" height="220" /></td>
    </tr>
  </table>
</div>

<br/>

<div align="center">
  <table width="100%">
    <tr>
      <th width="25%" align="center">Onboarding Tutorial</th>
      <th width="25%" align="center">Companion Quiz</th>
      <th width="25%" align="center">Pet Status (Level & Intimacy)</th>
      <th width="25%" align="center">Daily XP Missions</th>
    </tr>
    <tr>
      <td align="center"><img src="images/Tutorial.jpg" alt="Onboarding Tutorial" height="420" /></td>
      <td align="center"><img src="images/Pet_Decide.jpg" alt="Companion Quiz" height="420" /></td>
      <td align="center"><img src="images/Pet_Status.png" alt="Pet Status" height="420" /></td>
      <td align="center"><img src="images/Daily_Mission.png" alt="Daily XP Missions" height="420" /></td>
    </tr>
  </table>
</div>

### 3.3 AI Chat, Mood Diary & Reflections/Footprints

* **AI Emotional Companion Chat:** Users can talk freely with their pet (*Mina*) anytime for empathetic, non-judgmental emotional support.
* **Daily Mood Diary:** Calendar-based daily logging with quick mood tags (*Low, Calm, Happy, Angry*) and free-form journaling.
* **Reflections & Footprints (Event-Based Logging):** Guides users to record specific events through a structured flow (*Overall Mood Rating* $\rightarrow$ *Event Triggers* $\rightarrow$ *Specific Emotion Tags* $\rightarrow$ *Detailed Reflection*) and review them in a chronological timeline.

<div align="center">
  <table width="100%">
    <tr>
      <th width="20%" align="center">AI Companion Chat</th>
      <th width="20%" align="center">Daily Mood Diary</th>
      <th width="20%" align="center">Mood Calendar</th>
      <th width="20%" align="center">Adding a Reflection</th>
      <th width="20%" align="center">Reflections Timeline</th>
    </tr>
    <tr>
      <td align="center"><img src="images/AI_Chat.png" alt="AI Companion Chat" height="340" /></td>
      <td align="center"><img src="images/Mood_Diary1.jpg" alt="Daily Mood Diary" height="340" /></td>
      <td align="center"><img src="images/Mood_Diary2.jpg" alt="Mood Calendar" height="340" /></td>
      <td align="center"><img src="images/Addinf_Reflection_Footprints.png" alt="Adding a Reflection" height="340" /></td>
      <td align="center"><img src="images/Reflection_Footprints_page.jpg" alt="Reflections Timeline" height="340" /></td>
    </tr>
  </table>
</div>

### 3.4 AI Multi-Dimensional Emotion Analysis & Psychological Profile

* **Emotional Resilience Index (ERI):** Quantifies overall emotional regulation and resilience (e.g., *70 — Generally Stable*).
* **VAD 3D Emotion Model (Valence, Arousal, Dominance):** Visualizes emotional trajectories via an interactive **Emotion Circumplex** (Daily / Weekly / Monthly views), multi-line VAD trend graphs, and emotion distribution charts.

  > **Why VAD?** In MoodJu, the VAD model is **not** used to diagnose users or assign rigid labels to single sentences. Psychologists primarily need to know: *How volatile were the client's emotions over the past two weeks? Which events triggered stress? When did emotional peaks and troughs occur?* VAD excels at quantifying **trends, intensity, and context**, bridging the gap for first-time clients who struggle to recall or articulate their emotional timeline.

* **5-Dimensional Psychological Profile Radar Chart:** Evaluates five clinically inspired dimensions:
  1. **Emotional Stability** (情緒穩定度)
  2. **Emotional Diversity** (情緒多樣性)
  3. **Social Connectedness** (社會連結)
  4. **Regulation Language Strategies** (調節語言策略)
  5. **Cognitive Bias** (認知偏誤)

<div align="center">
  <table width="100%">
    <tr>
      <th width="50%" align="center">ERI Score & Emotion Circumplex</th>
      <th width="50%" align="center">VAD Multi-Line Trend & Distribution</th>
    </tr>
    <tr>
      <td align="center"><img src="images/Psychological_Profile1.png" alt="Psychological Profile Overview" height="460" /></td>
      <td align="center"><img src="images/Psychological_Profile2.png" alt="VAD Trend Analysis" height="460" /></td>
    </tr>
  </table>
</div>

### 3.5 Automated "Counseling Prep Card"

Designed with reference to real-world counseling clinic intake forms, MoodJu automatically synthesizes 7+ days of user records into a shareable **Counseling Prep Card** containing:

1. **Top 3 Recent Distress Issues** and recurring stress triggers.
2. **Personality Trait Summary** derived from longitudinal language patterns.
3. **Emotion Circumplex & 5D Psychological Profile Radar Chart**.
4. **Counseling Guidance Checklist:** Editable sections for *"Goals / Topics I want to discuss in therapy"* and *"Notes for myself or the therapist,"* exportable as an image card to bring directly to the first session.

<div align="center">
  <table width="100%">
    <tr>
      <th width="50%" align="center">Counseling Prep Card Editor & Preview</th>
      <th width="50%" align="center">One-Click Export & Sharing</th>
    </tr>
    <tr>
      <td align="center"><img src="images/Consultation_Card.png" alt="Counseling Prep Card" height="460" /></td>
      <td align="center"><img src="images/Consultation_Card_Output.png" alt="Counseling Prep Card Export" height="460" /></td>
    </tr>
  </table>
</div>

---

## 4. System Architecture and Core Technologies

To balance psychological rigor, real-time responsiveness, and strict data privacy, MoodJu adopts a decoupled frontend-backend architecture with hybrid AI verification:

* **Frontend Framework:** Built with **Flutter** and the **Flame** game engine to render smooth pet animations, interactive room physics, visual effects, and cross-platform UI.
* **Backend & Performance Optimization:** Powered by **Python Flask** connected to the frontend via **ngrok**. The backend utilizes **multithreading and batch processing** to handle concurrent messages, pairing **SQLite** as a local cache (achieving a **~20x** boost in read/write speed) with **Firebase** for long-term cloud backup.
* **Hybrid AI & Information Security:**
  * Connects via **OpenRouter** to the **GPT-5 model series** (for semantic understanding and empathetic dialogue) and **Llama Guard 4** (for risk detection).
  * Deploys a lightweight local **Taiwan LLM** alongside cloud models to form a **dual-model output verification mechanism**.
  * Implements defensive guardrails against malicious prompt injections, filtering out PII (Personally Identifiable Information) and high-risk safety factors.
* **Emotion Analysis Pipeline:** Combines **RAG (Retrieval-Augmented Generation)**, the **NRC-VAD Emotion Lexicon**, and LLM semantic analysis with standardized keyword extraction and long-text high-level concept analysis.

### 4.1 Responsive & Adaptive UI Design

To ensure a consistent and comfortable user experience across diverse mobile devices—from tall smartphones to square-aspect **foldable phones**—the frontend was engineered with **responsive Flutter layout constraints** and an **adaptive Flame game viewport**. Both the interactive 2D pet room (including furniture placement and action menus) and data-driven UI screens (such as settings and analytics) dynamically scale and reflow without clipping or distortion, regardless of screen dimensions or aspect ratio.

<div align="center">
  <table width="100%">
    <tr>
      <th width="50%" align="center">Foldable Phone — Interactive Room & Pet Menu</th>
      <th width="50%" align="center">Foldable Phone — Settings & Usage Dashboard</th>
    </tr>
    <tr>
      <td align="center"><img src="images/Folding_Phone_showcase1.jpg" alt="Foldable Phone Room Showcase" height="440" /></td>
      <td align="center"><img src="images/Folding_Phone_showcase2.jpg" alt="Foldable Phone Settings Showcase" height="440" /></td>
    </tr>
  </table>
</div>

---

## 5. System Validation and Experimental Results

To evaluate MoodJu's effectiveness in improving emotional awareness and logging consistency, we conducted a **7-day closed beta longitudinal study** with **12 participants**. Participants completed standardized psychological scales—including **ERQ** (Emotion Regulation Questionnaire), **CDS** (Cognitive Distortion Scale), and **PANAS** (Positive and Negative Affect Schedule)—before and after the 7-day period to examine convergent validity and synchronization with MoodJu's analytical metrics.

### Key Findings

* **83%** of participants showed measurable improvement in emotional stability within 7 days.
* **+40%** increase in positive emotion regulation language used in entries.
* **Increased Expression Willingness:** Participants' willingness to express emotions grew steadily with usage duration.
* **75%** reported that MoodJu helped them understand their emotions more clearly.
* **66%** expressed trust in MoodJu's AI emotion analysis results.
* **60%** agreed that virtual pet interactions helped them maintain consistent logging and boosted motivation.

---

## 6. Business Value, ESG & Future Outlook

### Business Model & Social Impact (ESG)

* **Accessibility First (B2C):** Completely free and anonymous for individual users (especially students and young adults who need support but cannot yet afford regular therapy).
* **Institutional Partnerships (B2B / B2G):** Licensing and institutional analytics dashboards for universities, corporate HR/EAP programs, counseling clinics, and public-sector research grants.
* **ESG Alignment:** Directly supports **UN SDG 3 (Good Health and Well-being)** and **SDG 10 (Reduced Inequalities)** by lowering financial and psychological barriers to mental health care.

### Future Outlook

1. **Psychometric Validation:** Expand sample sizes to further validate convergent validity between Day 1–7 app indicators and standardized clinical scales (ERQ, CDS, PANAS).
2. **Clinical Collaboration:** Partner directly with licensed counseling psychologists and clinics to refine the Counseling Prep Card format for clinical intake workflows.
3. **Community & Content Expansion:** Introduce moderated peer-support community features and expand interactive CBT/ACT practice modules within the Mood Library.
