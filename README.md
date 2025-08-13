# The Metabolic Mystery: Solving Your Body's Glucose Puzzle 
# [Link to Website](https://dklopstein.github.io/glucose-spike-analysis/) 

An interactive, data-driven storytelling experience that visualizes how different meals impact blood glucose levels in real time.  
Built with **D3.js** for dynamic visualizations and **Scrollama.js** for immersive scrollytelling animations, this project transforms complex metabolic data into an engaging narrative, empowering users to understand the effects of their diet on long-term health.

---

## 📖 Overview

Glucose levels play a pivotal role in metabolic health, with imbalances often serving as early indicators of conditions such as prediabetes and diabetes.  
This project uses **Continuous Glucose Monitoring (CGM)** data, meal composition records, and participant health metrics to create an interactive exploration of:

- How various macronutrient combinations (carbs, protein, fat, fiber) affect glucose spikes.
- The influence of BMI, pre-meal glucose, and dietary patterns on post-meal glucose responses.
- Key differences in glucose dynamics between healthy, prediabetic, and diabetic individuals.

---

## 🎯 Key Features

- **Interactive D3.js Visualizations**  
  Explore glucose responses through animated graphs and hover-enabled tooltips for meal-specific nutritional details.

- **Scrollama-Powered Scrollytelling**  
  Smooth, step-by-step animations triggered by scrolling, guiding the user through the narrative.

- **Dietary Pattern Classification**  
  Enter your own macro-nutrient data to see which category your diet aligns with — Healthy, Prediabetic, or Diabetic — based on clustering analysis.

- **Real-Time Scenario Simulation**  
  Adjust sliders for BMI, carbs, protein, fat, and pre-meal glucose to see how each variable affects glucose spikes.

- **Evidence-Based Insights**  
  Narratives rooted in public health statistics and real CGM data, emphasizing actionable takeaways for better metabolic health.

---

## 🛠️ Technologies Used

- **Frontend:** HTML5, CSS3, JavaScript (ES6+)
- **Data Visualization:** [D3.js](https://d3js.org/)
- **Scrollytelling Animation:** [Scrollama.js](https://github.com/russellgoldenberg/scrollama)
- **Data Source:** CGMacros dataset (cleaned and preprocessed)

---

## 🚀 Getting Started

### Prerequisites
- Any modern browser with JavaScript enabled.
- Local or hosted environment to serve static files (e.g., VSCode Live Server, Python's `http.server`).

### Installation
1. Clone this repository:
   ```bash
   git clone https://github.com/dklopstein/glucose-spike-analysis
   cd glucose-spike-analysis
2. Open index.html in your browser, or serve it locally:
   ```bash
   python -m http.server
---

## 📊 How to Use
1. Scroll Through the Story
Progress through the narrative to learn about glucose metabolism, risk factors, and the science behind spikes.

2. Interact with the Visualizations
    - Hover over meal points for nutritional details.
    - Adjust sliders to simulate different diets, BMI values, and pre-meal glucose levels.
    - Enter your macro-nutrient intake to classify your diet’s metabolic risk.

3. Observe the Results
Watch the visualizations adapt in real-time as you experiment with different inputs.

---

## 📈 Insights & Applications
This project provides a tangible, personalized understanding of how food choices affect glucose stability. Potential applications include:

- Personal Health Education: Helping individuals make informed dietary choices.
- Public Health Campaigns: Creating accessible tools for raising awareness about diabetes risk factors.
- Research Communication: Translating scientific findings into interactive experiences for broader audiences.

---

## 👥 Authors
Developed by Derek Klopstein, Khushi Raghuvanshi, and Phuc Cao Tran — turning raw metabolic data into meaningful, interactive stories.