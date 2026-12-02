# Gregorius Reynard Lin

AI engineer in the Greater Toronto Area. I build AI products and tools for coding agents, and I train small language models.

I'm in my final year of the Honours Bachelor of Artificial Intelligence at Durham College (4.86/5.0 GPA). I'm looking for a full-time new-grad role starting spring or summer 2027 in AI/ML or software engineering. I'm authorized to work full-time in Canada on a Post-Graduation Work Permit, so no sponsorship needed.

[LinkedIn](https://www.linkedin.com/in/reynardlin) · [tapverdict.com](https://tapverdict.com) · reynardlin1810@gmail.com

## Featured work

### [Prolonged RL with an LLM overseer](https://github.com/ReynardL/llm-overseer-rl)

I let Claude Fable 5.2 adjust the training settings on the fly while Qwen3-1.7B learned to fix Python bugs. The small model went from solving 21.1% of test tasks to 71.1%, compared to 49.6% with normal training. However, this is one run of each. All of it ran on one 8GB GPU.

Python, PyTorch, Hugging Face TRL

### [Verdict](https://tapverdict.com)

A live, no-login app that tells Canadians which of their credit cards to use for each purchase to maximize cashback. It cites the exact line in the card's terms behind every answer, and AI is only used to classify merchants. I co-founded it and wrote the code. It's at 200+ users.

Next.js, Vercel

### Exoshell

A Claude Code plugin that sends coding tasks to several AI coding agents, each working in its own isolated Git clone. A change can't merge until its checks pass and a different model has approved that exact commit. I use it to build itself and my other projects. It's currently a work in progress, and I'm refining it before making it public.

Node.js, no dependencies

## More projects

- **[Emergent Reasoning](https://github.com/ReynardL/EmergentReasoning):** I ran DAPO reinforcement learning on Qwen2.5-1.5B with one 8GB GPU. GSM8K accuracy went from 50.4% to 68.0%, and I traced most of the gain back to answer formatting rather than the reasoning improvement I'd expected.
- **[Abi](https://github.com/ReynardL/Abi-Financial-Assistant):** A desktop financial assistant with 13 MCP tools. Merchant names are replaced with codes before any model call, so no raw financial data ever reaches the API.
- **[Bankruptcy Predictor](https://github.com/ReynardL/Bankruptcy-predictor):** XGBoost on 30 financial ratios (0.94 ROC AUC) with SHAP explanations, served with FastAPI on Google Cloud Run.
- **[Live Emotion Classifier](https://github.com/ReynardL/EmotionClassifier):** A 5.6M-parameter CNN with spatial attention that recognizes five emotions from a live webcam feed.
- **[Skin-lesion transformers](https://github.com/Sxres/SkinCancerImageClassificationResearch):** A 4-person study of six pretrained vision models on dermoscopy images. I ran most of the experiments and wrote the shared training and evaluation code.

## Experience

- **Research Assistant, Durham College AI Hub (November 2026 to present):** I build AI solutions for client companies, from data analysis and advisory to fully integrated systems.
- **Co-Founder and Founding Engineer, Verdict (June 2026 to present):** I wrote the code and ran the business outreach.
- **AI Engineering Intern (co-op), Intransigense Technologies (May to August 2026):** I was project lead on a 3-person engineering team. We built an AI video studio for a marketing CRM, then a social media manager that plans, creates, and publishes a brand's weekly posts.

## Stack

| | |
| :--- | :--- |
| Languages | Python, TypeScript, JavaScript, SQL |
| Machine learning | PyTorch, Hugging Face (Transformers, TRL), scikit-learn, XGBoost, TensorFlow, Keras, OpenCV, pandas |
| LLM tooling | Claude API, OpenAI API, MCP, RAG, evals |
| Backend and cloud | FastAPI, Node.js, AWS Lambda, Google Cloud, Docker, PostgreSQL, MongoDB |
| Frontend | React, Next.js, Vue.js, Electron |
