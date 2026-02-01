# Caffeine Coders Final Project

Agentic AI for Smart Payment Operations

This project implements an agentic AI system that autonomously manages payment operations for a fintech environment. The system continuously observes payment behavior, reasons about failures, decides optimal actions, executes them with safety guardrails, and learns from outcomes. A dashboard interface allows human oversight and interaction.

---

## Project Overview

The system is designed to act as a real-time payment operations manager. It detects payment failures, issuer instability, latency spikes, and retry storms, and then takes corrective actions while balancing success rate, latency, cost, and operational risk.

The solution demonstrates a complete observe to reason to decide to act to learn loop, with explainability and human-in-the-loop controls.

---

## Key Features

- Real-time payment transaction simulation
- Sliding window memory for recent transactions
- Automated reasoning for failure pattern detection
- Risk-aware decision making
- Human approval for medium-risk actions
- Ethical and operational guardrails
- Counterfactual impact analysis
- Learning from previous actions
- Chaos and stress testing mode
- Interactive dashboard interface
- Modular and extensible architecture

---

## Repository Structure

- backend  
  - Contains the complete agentic AI backend logic  
  - Includes transaction simulation, memory, reasoning, decision, action execution, and learning modules  
  - Also contains the integrated frontend controller code that connects the agent to the dashboard  

- frontend  
  - Contains UI-related files and assets  
  - Can be used for additional frontend separation or enhancements  

- venv  
  - Python virtual environment  
  - Not included in version control  

- README.md  
  - Project documentation  

---

## How the System Works

The agent operates in a continuous loop:

- Observe  
  - Ingests live or simulated payment transaction data  

- Reason  
  - Detects patterns such as issuer degradation, high latency, or global failure spikes  

- Decide  
  - Chooses appropriate actions while considering risk, confidence, and policies  

- Act  
  - Executes actions such as suppressing issuers, adjusting retries, or alerting operations  
  - Respects safety constraints and human approval requirements  

- Learn  
  - Evaluates outcomes using counterfactual analysis  
  - Adjusts confidence and future decisions  

---

## Guardrails and Safety

The agent enforces strict ethical and operational boundaries:

- Human approval required for medium-risk actions
- Maximum limit on automated issuer suppression
- Cannot disable fraud detection systems
- Cannot modify customer personally identifiable information
- All actions logged for audit purposes
- Confidence decay to prevent repeated ineffective actions
- Hard stop on suspected fraud or compliance violations

These guardrails ensure safe and explainable autonomy.

---

## Running the Application

Steps to run the project locally:

- Create and activate a virtual environment  
  - python -m venv venv  
  - venv\Scripts\activate  

- Install dependencies  
  - pip install -r requirements.txt  

- Run the dashboard  
  - streamlit run app.py  

Once running, the dashboard displays live metrics, reasoning insights, decisions, actions, learning feedback, and system status.

---

## Using the Dashboard

From the dashboard, users can:

- Start or stop the agent
- Enable chaos or stress testing mode
- View real-time system metrics
- Inspect agent reasoning and confidence
- Approve or reject agent decisions
- Observe counterfactual impact comparisons
- Monitor ethical and safety constraints

The dashboard is designed as an operations command center for clarity and trust.

---

## Deployment Notes

The project can be deployed using platforms such as:

- Streamlit Cloud
- Render
- Heroku
- Docker-based cloud environments

Ensure sensitive credentials are not committed to the repository.

---

## Intended Audience

This project is suitable for:

- Hackathon evaluations
- Fintech system design demonstrations
- Agentic AI research showcases
- Engineering interviews
- Operational AI use case discussions

It emphasizes explainability, governance, and human-AI collaboration.

---

## Credits

Developed by Caffeine Coders  
Author: Vedant

---

## License

Specify the license for this project here.
