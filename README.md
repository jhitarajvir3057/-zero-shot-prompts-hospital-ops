# Zero-shot Prompts for Hospital Operations
**Course:** Prompt Engineering, AI & ML | MBA Healthcare, Chitkara Business School | Day 1  
**Author:** Rajvir Singh  

## The idea
A zero-shot prompt gives the AI no examples, so the instructions must be very clear. I used the R-T-C-F-C pattern: Role, Task, Context, Format, Constraints.

## The five tasks
| Task | Weak score | Strong score |
| :--- | :---: | :---: |
| Explain bed occupancy rate to front-desk staff | 2/5 | 5/5 |
| Summarise a NABH news paragraph | 2/5 | 5/5 |
| Classify a patient complaint | 3/5 | 5/5 |
| Translate a fasting instruction to Hindi or Punjabi | 2/5 | 5/5 |
| Email a TPA about a delayed claim | 2/5 | 5/5 |

## Best prompt (example)
> **Role:** You are a Bilingual Pre-Operative Patient Coordinator at a private hospital in Ludhiana, Punjab.  
> **Task:** Translate the provided English pre-surgery fasting instruction into warm, clear, everyday Hindi and Punjabi (Gurmukhi script) suitable for elderly patients and family attendants.  
> **Context:** Misunderstood fasting rules lead to last-minute surgery cancellations or anesthesia safety risks. Local families often ask whether chai, lassi, roti, or morning sugar/BP pills count as food.  
> **Format:** Present the Hindi translation first and the Punjabi (Gurmukhi) translation second, each formatted as 4 short bullet points (6-Hour Rule, 2-Hour Water Rule, Daily BP/Heart Medicines, Diabetes/Blood Thinners) followed by a 1-line doctor-override safety note.  
> **Constraints:** Use simple 6th-grade spoken language rather than stiff literal textbook translation; avoid English medical jargon like "NPO" or "aspiration"; never alter the 6-hour/2-hour timings or add medication dosage advice; keep each language version under 140 words.

## What I learned
Without examples, a lazy one-line prompt produces generic answers that miss hospital safety rules and local patient context. Defining the Role, Task, Context, Format, and Constraints (R-T-C-F-C) turns AI into a practical hospital operations tool that delivers clear, structured, and clinically safe outputs on the first try.

## Files
- `prompts.md` - all five strong prompts, ready to reuse
- `Zero_Shot_Prompt_Log.xlsx` - weak vs strong prompt log

## Skills shown
Zero-shot prompting | R-T-C-F-C prompt design | Prompt logging | CLO02

## AI use
Outputs were generated with ChatGPT and Gemini. Prompts and scores are my own.
