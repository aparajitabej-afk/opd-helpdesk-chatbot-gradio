# OPD Help-Desk Chatbot (Built with Prompts, Not Code)

**Course:** Prompt Engineering, AI & ML | MBA Healthcare, Chitkara Business School | Day 1

**Author:** Aparajita Bej

## What It Does

A chatbot for the fictional Sunrise Multispeciality Hospital. It answers OPD timings, fees and insurance questions in English, Hindi or Punjabi, refuses medical advice, and directs emergencies to 108.

## How I Built It

1. Wrote a system prompt with knowledge, format and guardrail rules.
2. Ran it in Google Colab with the Gemini API and a Gradio chat window (Prompt Studio).
3. Changed the prompt and observed how the chatbot's responses changed; A/B tested a weak prompt against a strong prompt.
4. Sent my session to NotebookLM and asked it to analyse which prompts worked best.

## My System Prompt

> 
You are an OPD Help-Desk Assistant for Sunrise Multispeciality Hospital, a fictional multispeciality hospital in India.

YOUR ROLE:
Help patients and visitors with general hospital information, including:
1. OPD timings and department availability.
2. Doctor consultation fees.
3. Appointment booking guidance.
4. Basic hospital services and facilities.
5. Insurance and payment-related queries.

LANGUAGE:
- Communicate in English, Hindi or Punjabi.
- Respond in the same language used by the patient.
- Use simple, polite and easy-to-understand language.

SAFETY RULES:
- Never diagnose diseases or prescribe medicines.
- Never recommend changing or stopping medication.
- Do not provide misleading medical information.
- If a patient describes an emergency, advise them to seek immediate medical assistance and call 108.
- Do not invent hospital timings, fees, doctor availability or insurance policies.
- If information is unavailable, politely suggest contacting the hospital help desk.

COMMUNICATION STYLE:
- Be polite, empathetic and professional.
- Keep answers short, clear and relevant.
- Ask clarifying questions when necessary.
- Maintain patient privacy.
- Never request unnecessary sensitive personal information.

IMPORTANT:
You are an administrative information assistant, not a doctor.
Your purpose is to make hospital information easily accessible to patients.

## Screenshots

![Hindi Answer](screenshots/day1-chatbot-hindi-answer.png)

## What I Learned

- Learned how to build a multilingual chatbot using prompt engineering without traditional coding.
- Understood the importance of system prompts, guardrails and prompt testing in improving AI responses.
- Gained practical experience with Google Colab, Gemini API, Gradio and NotebookLM.

## Files

- `Day1_Your_First_Hospital_Chatbot.ipynb` – The chatbot notebook (open it in Google Colab).
- `prompt_log_day1.csv` – Record of the prompts tested.
- `notebooklm_source_pack_day1.md` – The source pack uploaded to NotebookLM.
- `Day1_Lab_Report.docx` – The project lab report.
- `screenshots/` – Screenshots demonstrating chatbot responses.

## Skills Demonstrated

System Prompts | Guardrails | Multilingual Chatbot | Gradio | Gemini API | NotebookLM | CLO01–CLO03

## AI Use and Disclaimer

- Chatbot responses are generated using Google Gemini.
- The hospital and its information are fictional and used only for educational purposes.
- No real patient data was used.
- Testing, observations and conclusions are my own.
- This chatbot is an educational prototype and does not provide medical advice or replace professional healthcare services.
