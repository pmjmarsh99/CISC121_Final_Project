# Project Title: Ross Memorial ED Triage Board - Merge Sort Simulator

## Chosen Problem:  The Ross Memorial Hospital in Lindsay, Ontario often struggles with long wait queues and understaffing, 
which means that patients experience a delay in care, and nursing staff become overwhelmed with paperwork and organization on 
top of their medical priorities. To help this, I have created a merge sort simulator that nurses can use to keep hold of the patient waitlist,
while adapting to illness ranking. This way, the list can be updated based on change of symptoms, and patients can be seen in priority order.
I consulted my best friends from home, who are all nursing students in their last semester, who said that this is a real concern in the nursing
world. To prevent the algorithm from being abused, the triage nurses will be in control of the inputs, rather than giving full control to
the patient. The app can also simulate a busy ER, with pre-determined inputs so it can be used to train the nursing students as well!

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

Flowchart: 
<img width="2182" height="3086" alt="AdobeExpressPhotos_e12808ad86dc45c599722f38b9b7e5e0_CopyEdited" src="https://github.com/user-attachments/assets/0f1a9011-9e19-43d0-8302-d361db3c6fbb" />

## Steps To Run

pip install -r requirements.txt
rossmemorialtriageapp.py

Then open the colab link

## Render Link


## Testing and My Process

When I tried to run the queue with one patient, 


## Author and Acknowledgement

Author: Payton Marsh for CISC 121, Introduction to Computing Science, Queen's University

Sources: 
- CISC 121 Course Guidelines
- Gradio documentation
- Canadian Triage and Acuity Scale (CTAS) levels documentation, https://ctas-phctas.ca/wp-content/uploads/2018/05/participant_manual_v2.5b_november_2013_0.pdf
- Consultation: Nursing students at Trent University, Peterborough, ON


This project was developed with the Level 4 Aid of Claude Anthropic Sonnet 5.5 LLM. 
This tool was used to help brainstorm coding methods, clean and improve code, and guide 
the user on best approaches to complete the assignment. All mistakes and omissions are my own.

















