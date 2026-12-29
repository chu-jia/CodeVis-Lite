# CodeVis-Lite: A Multi-Agent Framework for Algorithm Visualization 

**Author:** Chu Jia  
**Course:** Multimodal AI - Monolithic Models and Agent-based Workflows (Fall 2025)  
**Instructor:** Jason Armitage  
**University of Zurich**

---

## Project Overview

**CodeVis-Lite** is a multi-agent system designed to bridge the gap between abstract code logic and concrete visual representations. Unlike traditional rule-based visualizers, this system leverages Large Language Models (LLMs) to dynamically parse, trace, and visualize Python sorting algorithms.

The framework orchestrates three specialized agents:
1.  **Agent 1: Logic Tracer** - Performs symbolic execution and decomposes code into discrete steps.
2.  **Agent 2: Visualization Generator** - Renders interactive bar charts based on logic traces.
3.  **Agent 3: Metacognitive Evaluator** - Acts as an "AI Tutor," verifying logic consistency and providing pedagogical feedback.

---

![CodeVis-Lite interface](docs/interface.png)

## Video Demo

See the system in action here:  
**[Watch the CodeVis-Lite Demo Video](https://drive.google.com/file/d/1mFiIkcpBcpbWLTUXu4d5ySDoOowx8g7S/view?usp=sharing)**

---

## Key Features

* **Hybrid Online/Offline Architecture**:
    * **Online Mode**: Uses Google Gemini API for real-time analysis of custom user code.
    * **Offline Mode (Safe Mode)**: Automatically falls back to a local Knowledge Base (Question Bank) if the API is unreachable, ensuring stability during presentations.
* **Interactive Dashboard**: A user-friendly web interface built with Streamlit.
* **Dynamic Custom Input**: Users can modify array values or code logic (e.g., `arr = [5, 3, 8, 1, 2]`) and see immediate visual results.
* **Metacognitive Scaffolding**: The system detects logical errors (e.g., ineffective sorting loops) and provides constructive feedback scores (0-100).

---

## Project Structure

```text
CodeVis-Lite/
├── app.py                 # Main application (Streamlit + multi-agent logic)
├── requirements.txt       # Python dependencies
├── trace.json             # Sample logic trace
├── final_dashboard.html   # Offline visualization demo
└── docs/interface.png     # Screenshot
```

---

## Installation & Setup

### 1. Prerequisites

* Python 3.8 or higher
* An active internet connection (for Online Mode features)

### 2. Get the Code

```bash
git clone https://github.com/chu-jia/CodeVis-Lite.git
cd CodeVis-Lite
```

### 3. Install Dependencies

Run the following command:

```bash
pip install -r requirements.txt

```

---

## How to Run

1. **Start the Application**:
Run the following command in your terminal:
```bash
streamlit run app.py

```


2. **Access the Interface**:
* The application will automatically open in your default web browser.
* Local URL: `http://localhost:8501`



---

## User Guide

### Mode 1: Question Bank (Offline/Demo)

* **Select "Question Bank"** in the left sidebar.
* Choose an algorithm (e.g., *Bubble Sort*, *Selection Sort*).
* **Result**: Instantly loads a verified trace. Perfect for demonstrating the system without API latency.

### Mode 2: Custom Code (Online)

* **Select "Custom Code"** in the sidebar.
* Edit the Python code in the text area (e.g., change the input array or logic).
* Click **"Generate Visualization"**.
* **Result**: The agents will reason about your code in real-time.
* *Note: Requires a Google Gemini API key in the `GEMINI_API_KEY` environment variable.*



---

## API Key

Online Mode needs your own Google Gemini API key, set as an environment variable before you start the app:

```bash
# macOS / Linux
export GEMINI_API_KEY="your-key"

# Windows PowerShell
$env:GEMINI_API_KEY="your-key"
```

Without a key, or if the API fails, the app switches to **Safe Mode** and serves pre-computed examples. Never commit your key.

---

**© 2026 Chu Jia. Submitted for the Seminar Paper "CodeVis-Lite".**

```
