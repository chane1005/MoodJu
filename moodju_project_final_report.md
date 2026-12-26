# Moodju: An AI-Driven Pre-Counseling Emotion Organization and Virtual Companion System — Project Final Report

## 1. Project Background and Research Motivation

### 1.1 Current State of Youth Mental Distress and the Help-Seeking Gap
In modern society, young adults and students frequently face multiple pressures stemming from academics, interpersonal relationships, and future career directions. According to a survey by the John Tung Foundation, 1 in 5 university students (18.7%) and 1 in 7 high school/vocational students (13.3%) in Taiwan exhibit significant depressive tendencies. However, only 10% of these students actively seek counseling support, and up to 75% are unwilling or do not know how to discuss their struggles with their parents. On the clinical side, while anxiety and depression ideally require over a year of continuous treatment for substantial improvement, National Health Insurance statistics reveal that 32.42% of patients in Taiwan discontinue treatment after fewer than three visits.

### 1.2 The "Ice-Breaking Dilemma" of First-Time Counseling and Pain Points of Existing Tools
Through preliminary interviews with several counseling psychologists and individuals with therapy experience, our team identified that the "first counseling session" is often the hardest threshold to cross. Due to unfamiliarity between both parties, clients frequently feel nervous, resistant, or struggle to articulate their thoughts, making it difficult to open up. Meanwhile, psychologists find it challenging to grasp the client's core issues within a limited initial session. Consequently, significant time is spent breaking the ice and exploring without clear direction, leaving clients frustrated and lowering their willingness to return.

Furthermore, while numerous mental health applications exist on the market, they generally suffer from functional fragmentation and low user retention (studies indicate that 74% of health app users stop using them within 10 sessions):
* **Mood Diaries:** Visually appealing and convenient for logging, yet lacking deep psychological frameworks and systematic analysis.
* **AI Chatbots:** Offer immediate companionship and stress relief, but their conversational logic may not align with clinical psychological theories.
* **Psychological Exercise Tools:** Scientifically and systematically structured, yet lacking fun and interactive incentives, creating too high a barrier for unmotivated beginners prior to counseling.

---

## 2. System Positioning and Core Philosophy

**Moodju** is positioned as an **"Emotion Organization and Preparation Tool Before Your First Counseling Session."** Rather than replacing professional psychologists or providing clinical medical diagnoses, the system is grounded in psychological theories such as Cognitive Behavioral Therapy (CBT) and Automatic Thoughts. By integrating Natural Language Processing (NLP) with gamified companionship mechanisms, Moodju helps users untangle chaotic thoughts during fragmented daily moments.

Before stepping into the counseling room, Moodju transforms a user's scattered diaries, conversations, and stressors into structured information that is "clear for the user to articulate and easy for the psychologist to understand," shortening the initial exploration phase and enabling productive progress right from the first session.

---

## 3. System Architecture and Core Functional Modules

To balance theoretical rigor, user retention, and data privacy/security, Moodju is developed using a decoupled frontend-backend design and a hybrid AI architecture:

### 3.1 System Technical Architecture
* **Frontend Interaction and Visuals:** Built with **Flutter** and the **Flame** game engine, centered around the user's personalized "virtual room," delivering smooth pet animations, visual effect feedback, and an intuitive user interface.
* **Backend Services and Data Storage:** Powered by **Python Flask** for core API services and connected to the frontend via **ngrok**. The backend incorporates multithreading and batch processing to handle high-concurrency messages, combining **SQLite** as a local cache (boosting read/write speeds by approximately 20x) with **Firebase** for long-term cloud backup.
* **Hybrid AI Models and Information Security:** Connects to the **GPT-5 model series** via **OpenRouter** for semantic understanding and conversational guidance. It integrates **Llama Guard 4** alongside a locally deployed lightweight **Taiwan LLM** to form a "dual-model output verification mechanism." This prevents malicious prompt injections, filters out private information and high-risk content, and ensures conversational safety as well as localized linguistic relevance.

### 3.2 Three Core Functional Modules
* **AI Multi-Dimensional Emotion Analysis & Psychological Profile:**
  Combining a Retrieval-Augmented Generation (RAG) architecture, the **NRC-VAD Emotion Lexicon**, and LLM semantic understanding, the system converts daily conversations and diary entries into quantifiable emotion scores. Utilizing the **VAD Model (Valence, Arousal, Dominance)**, it tracks emotional fluctuations and intensity over time while identifying underlying automatic thoughts and cognitive distortion patterns from a psychotherapeutic perspective to enhance user self-awareness.
* **Gamified Virtual Pet Nurturing Mechanism:**
  To overcome the difficulty of maintaining consistent logging in traditional mental health tools, Moodju transforms "emotion logging" into an interactive experience of "caring for a virtual pet." Users' diary entries and exercises become food and nourishment for their pet's growth. The pet reacts emotionally (e.g., happy or sad) based on interactions, and users can complete daily quests, gain experience points to level up, and unlock new interactions. This fosters long-term retention through companionship and fun, thereby accumulating more comprehensive psychological history data.
* **Automated "Counseling Prep Card":**
  Designed with reference to the intake requirements of actual counseling clinics, the system automatically synthesizes long-term user data into a structured preparation report covering:
  1. **Core Distress Summary** and stress-triggering events.
  2. **Emotion Trend Charts** (illustrating emotional peaks, troughs, and contextual fluctuations).
  3. **Psychological Profile Radar Chart** and **Personality Trait Analysis**.
  4. **Counseling Guidance Checklist:** Helps users pre-organize "questions to ask the psychologist," "expectations for counseling," and "desired directions for change," bridging the final mile toward seeking professional help.

---

## 4. System Validation and Experimental Results

To verify Moodju's practical effectiveness in fostering emotional awareness and logging motivation, the team conducted a **7-day longitudinal tracking experiment**. Participants completed standardized psychological scales—covering constructs such as cognitive bias, emotional stability, emotion regulation strategies, and social connectedness—both before and after using the app to evaluate convergent validity and synchronization between system analytics and scale variations. Experimental feedback demonstrated highly positive outcomes:
* **83%** of participants gave an overall positive evaluation.
* **75%** of participants felt Moodju helped them understand their emotions more deeply and clearly.
* **66%** of participants expressed trust in the emotion analysis results generated by the system.
* **60%** of participants agreed that virtual pet interactions effectively boosted their motivation to log consistently and increased retention.

---

## 5. Conclusion and Future Outlook

Moodju successfully integrates clinical Cognitive Behavioral Therapy theories, multi-dimensional emotion quantification technologies, and gamified interaction design to create a low-barrier, high-privacy, and empathetic emotion organization platform for young adults lacking counseling experience. The system not only addresses the high attrition rate common in mental health apps, but also alleviates the information asymmetry and anxiety of first-time counseling through the tangible "Counseling Prep Card."

Moving forward, the team will continue refining the conversational model's localized empathy based on user feedback, while further expanding interactive CBT practice modules (such as mindfulness breathing and cognitive restructuring simulations) and anonymous peer-support community features. We hope Moodju serves as a guiding light for help-seekers in moments of confusion, accompanying more individuals as they take their first step toward mental health care.