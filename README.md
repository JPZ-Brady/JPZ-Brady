## Hi, I'm Brady

MSc Advanced Computer Science (Artificial Intelligence) at the University of Leeds, 2026–27.

I build applications on top of large language models (retrieval, tool-use agents, structured
extraction) and measure whether they actually work, with small evaluation sets and the numbers
written down, including the ones that did not improve.

### Projects

| Project | What it does | How it is checked |
|---|---|---|
| [notes-rag](https://github.com/JPZ-Brady/notes-rag) | Question answering over lecture recordings; every sentence of an answer cites the course, date and time in the recording | 30-question evaluation on public MIT OpenCourseWare lectures: Hit@5 77%, answer accuracy 87% |
| [job-agent](https://github.com/JPZ-Brady/job-agent) | Tool-use agent on the Claude API: reads a job advert, extracts the requirements as JSON, scores the job against a resume and updates a tracker | Field-by-field extraction evaluation on 5 real UK graduate adverts (small, stated as such); 36 offline tests against a fake API |
| [lecture-notes](https://github.com/JPZ-Brady/lecture-notes) | Offline pipeline from an English lecture recording to structured Chinese study notes, checked against the slides | Built for, and used on, my own MSc lectures |
| [english-learning](https://github.com/JPZ-Brady/english-learning) | Offline flashcard app with FSRS spaced repetition and Claude-generated example sentences and quizzes | Every generated card is checked in code; a 20-word spot check and its failures are in the README |

### Now

- Red-teaming my job agent: prompt injection hidden in web pages and tracker rows, judged in code,
  then adding defences.
- Perception sub-team of Gryphon Racing, the University of Leeds Formula Student AI team (YOLO cone
  detection).

### Tools

Python · Claude API (tool use, structured outputs) · sentence-transformers · Node.js ·
PyTorch and ROS 2 (learning)
