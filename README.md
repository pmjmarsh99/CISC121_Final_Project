# Project Title: Ross Memorial ED Triage Board - Merge Sort Simulator

## Chosen Problem:  The Ross Memorial Hospital in Lindsay, Ontario often struggles with long wait queues and understaffing, 
which means that patients experience a delay in care, and nursing staff become overwhelmed with paperwork and organization on 
top of their medical priorities. This app lets a user build a fictional waiting-room queue and uses Merge Sort to order it 
by CTAS triage level (1 = most urgent, 5 = least urgent), showing every step so learners such as nursing students can see how the order is built. 
I consulted my best friends from home, who are all nursing students in their last semester, who said that this is a real concern in the nursing
world. This is a simplified, fictional training tool, not for real clinical use.
In real triage, nurse judgment decides priority within a level, and a real version would have only triage nurses entering patients.

## Chosen Algorithm
**Merge Sort**, written by hand in app.py (no `sorted()` or `.sort()`).

**Why it works for my scenario:** Merge Sort is stable, so patients with the same CTAS level stay in arrival order and nobody jumps the line. It always takes about n log n steps, and its split and merge phases are easy to show visually.

**Preconditions:** the queue list is always in arrival order, because patients are only added to the end. At least 2 patients are needed to sort (maximum 15 for app simplicity). CTAS must be a whole number from 1 to 5, and the complaint can't be blank. Otherwise the app shows an error message.

## DEMO (Shortened version, full version located on GitHub Repo)
https://github.com/user-attachments/assets/2997b21e-d28f-49ec-a111-354ad22e4a5d

## Problem Breakdown and Computational Thinking
- DECOMPOSITION: check the input, split the queue into halves until each has 1 patient, merge the halves by comparing the front patients, save each step, show the steps and the result
- PATTERN RECOGNITION: the same “split, sort, merge” pattern repeats at each level, and every merge repeats “compare the two front patients and take the more urgent one”
- ABSTRACTION: shown = each patient’s number, CTAS level (colour), complaints, the part being worked on and which two patients are compared. Hidden elements include indexes, the temporary lists and the recursion details. 
- ALGORITHM DESIGN:  inputs (add patient/ random queue) to the process (validate then use merge_sort to save steps) then output (colour coded cards for each step with a slider, and simple results).

Action items (highlights)
Purple = item being worked on
Green (ring) = patient assigned to be looked at next
Purple (ring) = the patient just compared to. 

Keeping the user-facing action items simple helps the trainees understand the 
effectiveness of the app, rather than the semantics behind how it works

Flowchart: 
<img width="2182" height="3086" alt="AdobeExpressPhotos_e12808ad86dc45c599722f38b9b7e5e0_CopyEdited" src="https://github.com/user-attachments/assets/0f1a9011-9e19-43d0-8302-d361db3c6fbb" />

## Steps To Run

pip install -r requirements.txt
app.py

Open http://127.0.0.1:7860 in your browser. (On Windows, use `py` instead of `python` if needed.) 
The app can also run in Google Colab, which prints a public link.

## Render Link

https://cisc121-final-project-jn5p.onrender.com/

Please let me know if you come across any issues! I am happy to share again :)

## Testing and My Process

## Testing
Automated tests: `python -m pytest -v` ( `sorted()` is used only inside the tests).

| What I tried | Expected | Actual |
|---|---|---|
| Queue with 1 patient, or empty | Error: add at least 2 patients | Pass |
| Already sorted / reverse order | Correct order | Pass |
| All the same CTAS level | Arrival order unchanged | Pass |
| CTAS of 0, 6, 2.5 or blank | Error message, patient not added | Pass |
| 16th patient | "Queue is full" message | Pass |

Queue with 0 or 1 patient example
https://github.com/user-attachments/assets/ad7e9cd5-ca02-4cbb-bb1c-daf9ad5784c3

## Author and Acknowledgement

Author: Payton Marsh for CISC 121, Introduction to Computing Science, Queen's University

Sources: 
- CISC 121 Course Guidelines
- Gradio documentation
- Canadian Triage and Acuity Scale (CTAS) levels documentation, https://ctas-phctas.ca/wp-content/uploads/2018/05/participant_manual_v2.5b_november_2013_0.pdf
- Consultation: Nursing students at Trent University, Peterborough, ON


This project was developed with the Level 4 Aid of Claude Anthropic Sonnet 5.5 LLM. 
This tool was used to help brainstorm coding methods, clean, generate and enhance code, and assist 
the user on best approaches to complete the assignment. All mistakes and omissions are my own.

















