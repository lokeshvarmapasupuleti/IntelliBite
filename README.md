# 🍏 IntelliBite: Smart Contextual Nutrition

**IntelliBite** is a next-generation health assistant that leverages user behavior and contextual inputs to solve "decision fatigue" in healthy eating.

## 🚀 The Unique "Out-of-the-Box" Idea
Unlike standard calorie trackers, IntelliBite uses **Mood-to-Menu logic**. It recognizes that a user's ability to make healthy choices depends on their current state:
- **Low Energy/Tired:** Recommends high-protein, zero-prep snacks to prevent blood sugar crashes.
- **Stressed:** Recommends magnesium-rich foods (dark chocolate, seeds) to support the nervous system.
- **High Energy:** Suggests complex meal-prep recipes for when the user has the "bandwidth" to cook.

## 🛠️ Built With
- **Google Antigravity:** Used for agentic orchestration and rapid backend scaffolding.
- **FastAPI:** A high-performance Python framework for the core logic.
- **Stitch UI:** A reactive, interactive frontend designed for mobile-first usability.
- **Google Cloud Run:** Architected for serverless, scalable deployment.

## 🧠 Approach & Logic
1. **Context Capture:** Instead of manual logging, users select their current "vibe" (Tired, Stressed, Energetic).
2. **Intelligent Mapping:** The backend logic maps these emotional states to specific nutritional profiles.
3. **Smart Recommendations:** The AI assistant provides a single, high-impact suggestion to reduce choice paralysis.

## 📁 Project Structure
- `app/main.py`: The FastAPI "Brain" of the application.
- `ui/app.stitch`: The interactive Stitch UI component.
- `Dockerfile`: Production-ready container configuration for Cloud Run.
