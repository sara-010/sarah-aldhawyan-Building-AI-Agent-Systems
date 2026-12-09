# sarah-aldhawyan-Building-AI-Agent-Systems
Wasel is a bilingual (Arabic/English) digital assistant for passengers of Darb, a fictional transport authority. It checks trip status, explains fare and refund policies from its documents, and logs complaint tickets in the training environment. If data is missing or a policy can't be verified, it asks for what's needed or refers them to support.
### Day 1 (v0.1): Setting Up the Assistant and Defining Its Identity

Working in Google Colab, we wrote Wasil's instructions as a smart assistant for the Darb transit authority and defined the scope of what it handles. We then counted the tokens in a single request and estimated its cost, and built a retry mechanism that applies only to temporary errors, with a maximum number of attempts.


### Day 2 (v0.2): From the Rider's Message to Action

We turned the rider's message into four fields (route, date, complaint type and refund request) and validated them with a data schema that allows at most two repairs. If key information is missing, the assistant asks for it or refers the request to a staff member. We then connected Wasil to two tools, one to check trip status and one to file a complaint, and compared a fixed workflow with an agent loop to choose the maximum number of steps.


### Day 3 (v0.3): Answering from Policy Documents

We prepared Darb's documents by normalizing the Arabic text and splitting it into chunks, then compared three search methods: keyword, vector and hybrid. Wasil now attaches a source ID to every answer, and the code checks that the source exists and is in force. When the evidence is weak, the assistant abstains and refers the rider to a staff member; we chose the abstention threshold using calibration data. We also confirmed that it ignores instructions planted in documents.


### Day 4 (v1.0): Testing the Assistant and Shipping It as a Service

We built a 42-case evaluation set and checked the automated grader against human labels. We tested the safety checks for masking personal data and blocking planted instructions, then ran Wasil as a FastAPI service with `/health` and `/ask` endpoints and compared two runs.

## References
- [SDAIA Academy on GitHub](https://github.com/SDAIAAcademy)
- [AE-203 Course: Building AI Agent Systems](https://github.com/SDAIAAcademy/ae-203)
- [Course version used in this project](https://github.com/SDAIAAcademy/ae-203/tree/ba00f32aa651c0ed76e0c929ca916b63806a404f)
