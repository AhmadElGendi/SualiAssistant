# Suali Assistant V5.6 — Help

Detailed usage guide: screens, modes and common tasks.

<a name="hx-top"></a>

## Contents

- [1. Quick start](#hx-start)
- [2. Exam Library](#hx-library)
- [3. Import an exam](#hx-import)
- [4. Designer](#hx-designer)
- [5. Question types](#hx-types)
- [6. Exam screen](#hx-player)
- [7. Study, Practice, Exam](#hx-modes)
- [8. Study tools](#hx-tools)
- [9. Mistakes and revision](#hx-mistakes)
- [10. Sessions and scores](#hx-sessions)
- [11. Settings](#hx-settings)
- [12. Backup and moving](#hx-backup)
- [13. Troubleshooting](#hx-trouble)

The screens below are illustrations with sample data. Their buttons are not clickable. Numbers match the table under each screen.

<a name="hx-start"></a>

## 1. Quick start

**Workflow:** Open the HTML file in desktop Edge or Chrome → Set up the workspace → Import or create an exam → Choose a mode and start → Finish and review

1. **Open the HTML file in desktop Edge or Chrome:** Double-click the application file, or open it from the browser. Folder access needs desktop Edge or Chrome.
2. **Set up the workspace:** Click **Set up workspace** and choose where your data is saved.
3. **Import or create an exam:** Use **Add / Import Exam** for a file you have, or **New Exam** to write your own.
4. **Choose a mode and start:** Select the exam, pick Study, Practice or Exam, then click **Start session**.
5. **Finish and review:** Click **Finish** to get your score, then look at the answers and your mistakes.

> **Screen illustration**
>
> **Set up workspace** · ✕
>
> (1) Select your application folder or its existing **DATA** folder.
>
> (2) ☑ Reopen this DATA folder on future launches
>
> (3) · **Select folder** · (4) · **Temporary workspace** · **Cancel**

| No. | What it is | How to use it |
| --- | --- | --- |
| (1) | **Set up workspace** | Click **Set up workspace** in the top bar. Pick the folder that holds the app, or an existing DATA folder. A DATA folder is created if none exists. |
| (2) | **Remember folder** | Keeps only a reference to the folder, so you can reconnect next time. Your data stays in DATA. |
| (3) | **Select folder** | Allow read and write access when the browser asks. Later, use **Reconnect to last DATA**. |
| (4) | **Temporary workspace** | Keeps everything in memory only. **Export a full backup before closing**, or your work is lost. |

DATA holds five subfolders: **Exams**, **Images**, **Sessions**, **History** and **Settings**.

[↑ Back to contents](#hx-top)

<a name="hx-library"></a>

## 2. Exam Library

> **Screen illustration**
>
> **S** **Suali Assistant** · **● MyFolder/DATA** · **Workspace…** · **Close workspace**
>
> **Exam Library** · Designer · Sessions · Score History · Settings · Help · About
>
> **Exam Library** · (1) · **＋ Add / Import Exam** · **New Exam**
>
> Search exams, questions or answers (2):
>
> | Exam name | Questions | Sections | Updated |
> | --- | --- | --- | --- |
> | **Sample exam** (3) | 40 | 3 | Today |
>
> (4) · **Remove** · **Export Bank** · **Edit selected exam**
>
> **Start a session**
>
> Mode (5): Practice ▾
>
> Time (min) (6): 90 · Pass mark (%): 70
>
> Section (7): All sections ▾
>
> (8) ☐ Randomize questions ☐ Randomize choices
>
> (9) · **Start session →**

| No. | What it is | How to use it |
| --- | --- | --- |
| (1) | **Add / Import Exam** | Bring in questions from a document or an exported bank. |
| (2) | **Search** | Filters the list by exam name, code, question text or answer text. |
| (3) | **Exam row** | Click a row to select it. The right panel and the buttons then apply to it. |
| (4) | **Exam actions** | **Export Bank** downloads a JSON file with its images. **Edit selected exam** opens the Designer. **Remove** deletes the exam, and its saved sessions can no longer be resumed. |
| (5) | **Mode** | Study, Practice or Exam. See section 7. |
| (6) | **Time and pass mark** | Time is the countdown limit in Exam mode. Pass mark decides Pass or Fail. |
| (7) | **Section** | Study one section only, or all of them. |
| (8) | **Randomize** | Shuffles the question order, the choices, or both. |
| (9) | **Start session** | Opens the exam screen. |

[↑ Back to contents](#hx-top)

<a name="hx-import"></a>

## 3. Import an exam

**Workflow:** Add / Import Exam → Choose file → Pick a recognition profile → Check the preview and answer keys → Import questions

1. **Add / Import Exam:** Click this button in the Exam Library to open the import window.
2. **Choose file:** Select a PDF, DOCX, ODT, TXT or JSON file from your computer.
3. **Pick a recognition profile:** The profile tells the app how to find questions, choices and answers in a document. Start with Automatic detection. JSON banks do not need it.
4. **Check the preview and answer keys:** Open the questions in the preview and confirm that the text, choices and correct answers are right.
5. **Import questions:** Click **Import … questions** to save the exam in your library.

> **Screen illustration**
>
> **Add / Import Exam** · ✕
>
> (1) · **Choose file** · sample.docx
>
> Recognition profile (2): Automatic detection ▾
>
> (3) · **Manage RegEx profiles** · (4) · **Paste / edit document text** · **Reprocess**
>
> Exam name (5): Sample exam
>
> 40 questions recognized. Structural validation passed. (6) / ▸ 1. First question… / ▸ 2. Second question…
>
> **Cancel** · (7) · **Import 40 questions**

| No. | What it is | How to use it |
| --- | --- | --- |
| (1) | **Choose file** | PDF, DOCX, ODT, TXT or JSON. |
| (2) | **Recognition profile** | Start with Automatic detection. |
| (3) | **Manage RegEx profiles** | For unusual layouts: duplicate or add a profile, paste test text, click **Test recognition**, then **Save and select profile**. |
| (4) | **Paste / edit document text** | Paste text or correct it, then click **Recognize questions**. **Reprocess** runs the current profile again on the loaded text. |
| (5) | **Exam name** | Rename before saving. |
| (6) | **Preview** | Open each question and check the answer key. The check covers structure, not whether answers are true. The list shows up to 150 questions, and all are imported. |
| (7) | **Import** | Stays disabled while there are problems to fix. |

### A text layout that Automatic detection reads

```text
Question: 1
Which planet is known as the Red Planet?
A. Venus
B. Mars
C. Jupiter
Answer: B
Explanation: Iron oxide gives Mars its color.

Question: 2
Which two are even numbers? (Choose two.)
A. 2
B. 3
C. 4
Answer: A, C
```

> **Tip:** Scanned or image-only PDFs have no selectable text. Run OCR on them first. Picture-based questions such as hotspots must be built in the Designer.

[↑ Back to contents](#hx-top)

<a name="hx-designer"></a>

## 4. Designer: create and edit exams

**Workflow:** New Exam → Fill in Exam properties → Add Question → Mark the correct answers → Save to Library

1. **New Exam:** Starts an empty exam in the Designer.
2. **Fill in Exam properties:** Enter the title, exam number, version, passing score, duration and description.
3. **Add Question:** Adds one blank question. Type its text, choices and explanation.
4. **Mark the correct answers:** Tick the right choice or choices, so the app can score the question.
5. **Save to Library:** Saves the exam. If something is missing, a message names the question to fix.

> **Screen illustration**
>
> **S** **Suali Assistant** · **● MyFolder/DATA** · **Workspace…** · **Close workspace**
>
> Exam Library · **Designer** · Sessions · Score History · Settings · Help · About
>
> **Exam Designer** · **New** · **Open** · **Import Wizard** · (1) · **Save to Library**
>
> **Exam Explorer**
>
> (2) · **▣ Exam properties**
>
> **Section A** 1. First question 2. Second question
>
> (3) · **＋ Add Question**
>
> **Question 1**
>
> (4) · **Duplicate** · **Delete** · **↑ Move up** · **↓ Move down** · **Preview** · **Print**
>
> Question type (5): Single / multiple choice ▾ · Section (6): Section A
>
> Question text (7): Type the question…
>
> (8) Images in question area **＋ Image / paste** Exhibit **＋ Image / paste**
>
> (9) ☑ Answer A
>
> ☐ Answer B
>
> **＋ Add option** · **True / False**
>
> Explanation (10):
>
> Reference:
>
> (11) · **Export Exam**

| No. | What it is | How to use it |
| --- | --- | --- |
| (1) | **Save to Library** | Checks every question and saves the exam. Nothing is kept until you save. |
| (2) | **Exam properties** | Title, exam number, file version, passing score, duration and description. |
| (3) | **Add Question** | Adds a blank question. Click any item in the list to edit it. |
| (4) | **Question actions** | Copy, delete, reorder, preview or print the question. |
| (5) | **Question type** | Changing the type clears the answer key and targets. |
| (6) | **Section** | Questions with the same section name are grouped together. |
| (7) | **Question text** | Changing the text removes that question’s saved highlights. |
| (8) | **Images** | Click **＋ Image / paste**, or click the box and press **Ctrl+V**. PNG, JPEG, WebP or GIF, up to 12 MiB each. |
| (9) | **Answers** | Tick each correct choice. Every option has its own text, images, move and delete controls. Up to 26 options. |
| (10) | **Explanation and reference** | Shown when the answer is revealed. |
| (11) | **Export Exam** | Downloads the exam and its images as one JSON file. |

> **Tip:** To fix a question during a session, click **Edit question**, make the change, then click **Return to exam**. Your response to a changed question is reset.

[↑ Back to contents](#hx-top)

<a name="hx-types"></a>

## 5. Question types

| Type | How to build it | How to answer it |
| --- | --- | --- |
| **Single / multiple choice** | Tick one or more correct options. If the text says “choose two”, tick exactly two. | Click anywhere on an answer row. Click again to unselect. |
| **True / False** | Choose the choice type, then click **True / False** and tick the right one. | Click True or False. |
| **Fill in the blank** | Enter the accepted answers, one per line. | Type the answer. Capital letters are ignored. |
| **Build list / reorder** | Add the items in the **correct** order. | Drag items or use ↑ ↓. Click **Confirm order** if the shown order is already right. |
| **Matching** | Add targets, add items, then choose the correct target for each item. | Drag an item onto a target, or pick it from the drop-down. |
| **Image hotspot** | Choose an image, drag rectangles over it, and tick the correct area. | Click the spot on the image. |
| **Image drag-and-drop** | Choose an image, draw target areas, add items, and give each item its area. | Drag each item onto the image, or use the drop-down. |

[↑ Back to contents](#hx-top)

<a name="hx-player"></a>

## 6. The exam screen

> **Screen illustration**
>
> (1) · ☐ Mark for review · **Sample exam · Practice** · (2) · **Progress 3/40** · **Correct 5.0%** · **Wrong 2.5%** · **Elapsed 2:15**
>
> **Item 4 of 40** · (Section A, Q4)
>
> (3) · **↖ Select** · **▧ Highlight** · Color swatch (#fff09d) · Color swatch (#b6e0ff) · **✎ Pencil** · **⌫ Eraser** · **Clear pencil** · **Clear highlights**
>
> (4) · **Aa Font** · **Mistakes (1)** · **Edit question** · **⌕ Search** · **Arrange** · **Calculator** · (5) · **Settings** · **Edit UI**
>
> (6) **Which planet is known as the Red Planet?**
>
> ○ A. Venus
>
> ◉ B. Mars
>
> ○ C. Jupiter
>
> (7) **Correct answer:** B — Mars Explanation and reference appear here.
>
> Select 1 choice.
>
> (8) · **⏮ First** · **◀ Previous** · **Check Answer** · **Show Answer** · **Next ▶** · **Last ⏭** · Q \[ # \] · **Go**
>
> (9) · **Navigator** · **Save as & return** · **Finish** · **Close Session**
>
> (10) · **▶ Read** · **■ Stop** · **Voice** · **Pause** · (11) · 14 px ──●──

| No. | What it is | How to use it |
| --- | --- | --- |
| (1) | **Mark for review** | Flags the question with ⚑ so you can find it later. |
| (2) | **Status strip** | Progress, correct and wrong percentages of all questions, and the timer. |
| (3) | **Marking tools** | Select answers, highlight text or draw on the question. See section 8. |
| (4) | **Question tools** | Font, mistakes list, edit, search, arrange and calculator. |
| (5) | **Settings and Edit UI** | **Settings** changes behavior during the session. **Edit UI** lets you drag buttons between toolbars. Click **Done editing** to finish. |
| (6) | **Question area** | Click a row to answer. Click an image to enlarge it, except on target images. |
| (7) | **Answer panel** | Appears after Check Answer or Show Answer. |
| (8) | **Navigation** | **Check Answer** marks your response. **Next**, Previous, First, Last and Go also record it. To jump, type a number in Q and press Enter. |
| (9) | **Session controls** | **Navigator** opens the question map. **Save as & return** lets you name the session. **Finish** (End Exam in Exam mode) submits. **Close Session** saves and returns to the library. |
| (10) | **Voice and pause** | Read aloud, stop, choose voices, or pause the timer and hide the question. |
| (11) | **Font size** | Slide from 12 to 36 px. |

### Question navigator

> **Screen illustration**
>
> **Question navigator** · ✕
>
> **1** · **2** · **3 ⚑** · **4** · **5** · **6**
>
> **Review All ▾** · **Save mistakes**

Green is correct, red is wrong, ⚑ is marked. Click a number to jump. **Review All** lists every question with its status. Press **Esc** to close.

[↑ Back to contents](#hx-top)

<a name="hx-modes"></a>

## 7. Study, Practice and Exam workflows

|  | Study | Practice | Exam |
| --- | --- | --- | --- |
| Timer | Counts up | Counts up | Counts down, then submits automatically |
| Feedback while answering | Yes | Yes | Yes by default. Can be switched off. |
| Auto-advance after reading | Available | No | No |
| Read aloud before reveal | Question only | Question and choices | Question and choices |

### Study: learn the material

**Workflow:** Start in Study mode → Read the question → Show Answer and read the explanation → Highlight key words → Next

1. **Start in Study mode:** Choose **Study** in the Exam Library and click **Start session**.
2. **Read the question:** Read it and try to answer. For listening, click **▶ Read**.
3. **Show Answer and read the explanation:** Click **Show Answer** to see the correct choice and why. You can do this straight away.
4. **Highlight key words:** Choose **Highlight** and drag over the words you want to remember.
5. **Next:** Moves to the next question. To move on by itself, enable **Advance after reading** under Settings → Voice & Search (it advances while the answer is hidden). When you stop, click **Close Session** and resume later from Sessions.

### Practice: test yourself question by question

**Workflow:** Start in Practice mode → Select an answer → Check Answer → Next → Finish and retry mistakes

1. **Start in Practice mode:** Choose **Practice**, and a section if you want one, then click **Start session**.
2. **Select an answer:** Select the number of choices shown at the bottom of the screen.
3. **Check Answer:** Marks your answer at once. A wrong one is counted under **Mistakes**.
4. **Next:** Moves on to the following question.
5. **Finish and retry mistakes:** Click **Finish**, then **Mistakes** → **Practice wrong answers**.

### Exam: realistic simulation

**Workflow:** Turn off immediate feedback → Set time and pass mark → Answer and mark doubtful items → Review All → End Exam

1. **Turn off immediate feedback:** Go to Settings → **Exam Behavior** and untick **Show immediate feedback in Exam mode**. You may also untick the word underlining.
2. **Set time and pass mark:** In the Exam Library choose **Exam**, enter the minutes and pass mark, and tick the randomize boxes if you wish.
3. **Answer and mark doubtful items:** Answer and click **Next**. Tick **Mark for review** when unsure.
4. **Review All:** Open **Navigator** → **Review All** to find unanswered and marked questions.
5. **End Exam:** Submits the exam. You get the score, Pass or Fail, and counts of correct, wrong and unanswered. Then click **Review answers**.

> **Tip:** Unanswered questions count against the score. With immediate feedback on, Exam mode shows answers during the test.

[↑ Back to contents](#hx-top)

<a name="hx-tools"></a>

## 8. Study tools

| Tool | Steps | Good to know |
| --- | --- | --- |
| **Highlight** | Click a color swatch, then drag across text. Click highlighted text to remove it. | Question highlights are saved in the exam. Answer highlights are temporary. |
| **Pencil and Eraser** | Choose the tool and draw over the question. Click **↖ Select** to answer again. | Drawings are temporary and clear when you move on. |
| **Clear highlights** | Click it, then choose the current question or the whole exam. | Your answers are kept. |
| **Word underlining** | Shown on choice questions as Unique, Shared and Similar. | It compares the wording of choices. It does not show which is correct. |
| **Search the web** | ⌕ Search → whole question or one answer → tick websites → **Search selected websites**. | The text is sent to those sites. Allow pop-ups, or use the links shown. |
| **Find in exam** | ⌕ Search → **Find in exam** → type a word → click a result. | Questions outside the current session cannot be opened. |
| **Arrange** | Choose scope and similarity → **Analyze and preview** → save to this session, as a new exam, or replace the original order. | Based on repeated words. |
| **Read aloud** | ▶ Read starts or pauses, ■ Stop ends. **Voice** sets question voice, answer voice and speed. | Voices come from your browser. Some need the internet. |
| **Calculator** | Type or click an expression, then **=**. | + − \* / % and brackets. |
| **Automatic check** | Enable it under Exam Behavior. | Checks 2 seconds after the required number of choices is selected. |

[↑ Back to contents](#hx-top)

<a name="hx-mistakes"></a>

## 9. Mistakes and revision

**Workflow:** Answer wrongly → Open Mistakes → Practice wrong answers → Save them as an exam → Repeat until clear

1. **Answer wrongly:** The app records each wrong response in the session.
2. **Open Mistakes:** Click **Mistakes (n)** to list them. In Exam mode with feedback off, do this after finishing.
3. **Practice wrong answers:** Starts a new Practice session with only the questions still wrong.
4. **Save them as an exam:** Use **Save as Exam** in the Mistakes window to keep them for later.
5. **Repeat until clear:** Take that revision exam again until you answer everything correctly.

| I want to… | Do this |
| --- | --- |
| See mistakes during a session | Click **Mistakes (n)**. In Exam mode with feedback off, this works after you finish. |
| Retry only the wrong ones | Mistakes → **Practice wrong answers**. A new Practice session starts. |
| Keep them as a revision exam | Mistakes → **Save as Exam**, or **Save mistakes** in the navigator. Tick the box to include answers you later corrected. |
| Revisit an old attempt | Score History → **Mistakes**. |

[↑ Back to contents](#hx-top)

<a name="hx-sessions"></a>

## 10. Sessions and Score History

> **Screen illustration**
>
> **S** **Suali Assistant** · **● MyFolder/DATA** · **Workspace…** · **Close workspace**
>
> Exam Library · Designer · **Sessions** · Score History · Settings · Help · About
>
> | Session | Mode | Progress | Actions |
> | --- | --- | --- | --- |
> | Sample exam — Practice (1) | Practice | 3/40 | **Resume** · **Rename** · **Save as Exam** · **Mistakes** · **Delete** |

(1) **Session row:** an unfinished session can be resumed. A finished one opens for review. Deleting a session keeps the exam and the score history.

### Choices under Save as & return

| Option | Result |
| --- | --- |
| Named resumable session | Continue later from where you stopped. |
| New independent exam | A copy of this session’s questions as an exam. |
| Session and new independent exam | Both of the above. |
| Separate exam of wrong answers | Only the questions currently wrong. |

> **Screen illustration**
>
> **S** **Suali Assistant** · **● MyFolder/DATA** · **Workspace…** · **Close workspace**
>
> Exam Library · Designer · Sessions · **Score History** · Settings · Help · About
>
> **Score History** · **Export CSV**
>
> | Exam / session | Score | Result | Actions |
> | --- | --- | --- | --- |
> | Sample exam — Exam | 80.0% (32/40) | **Pass** | **Review** · **Retake** · **Mistakes** · **Delete** |

Only finished sessions appear here. **Review** opens the answers, **Retake** starts the same questions again, and **Export CSV** downloads the table for a spreadsheet.

[↑ Back to contents](#hx-top)

<a name="hx-settings"></a>

## 11. Settings

> **Screen illustration**
>
> **S** **Suali Assistant** · **● MyFolder/DATA** · **Workspace…** · **Close workspace**
>
> Exam Library · Designer · Sessions · Score History · **Settings** · Help · About
>
> (1) General (2) Exam Behavior (3) Appearance (4) UI Layout (5) Import Patterns (6) Voice & Search (7) Data Management (8) Backup & Restore
>
> **General** ☐ Randomize questions by default ☑ Show Previous button ☑ Enable Calculator

| No. | What it is | How to use it |
| --- | --- | --- |
| (1) | **General** | Default shuffling, which buttons appear, review after completion, and tooltips. |
| (2) | **Exam Behavior** | Automatic check, Exam feedback, mistake notice, live percentages and word underlining. |
| (3) | **Appearance** | Font, size, bold, italic, highlight and answer colors. Includes a restore button. |
| (4) | **UI Layout** | Restore the default toolbar layout. |
| (5) | **Import Patterns** | Manage RegEx recognition profiles. |
| (6) | **Voice & Search** | Voices and speed, read on navigation, auto-advance, and up to three search websites. A custom URL must contain **{query}**. Click **Save search websites**. |
| (7) | **Data Management** | Reload, change or forget the DATA folder, clear highlights, and delete all sessions or score history. |
| (8) | **Backup & Restore** | Full backup or configuration only. See section 12. |

[↑ Back to contents](#hx-top)

<a name="hx-backup"></a>

## 12. Backup, restore and moving to another computer

**Workflow:** Settings → Backup & Restore → Export Full Backup → Keep the ZIP safe → On the other computer, set up a workspace → Import Full Backup

1. **Settings → Backup & Restore:** Open the backup page on the computer that has your data.
2. **Export Full Backup:** Choose the components, then click **Export ZIP**.
3. **Keep the ZIP safe:** Copy the ZIP to a USB drive or another safe place. It includes the answers.
4. **On the other computer, set up a workspace:** Open the app there and select a folder for its DATA.
5. **Import Full Backup:** Pick the ZIP, choose the components, then click **Restore selected**.

| Task | Steps |
| --- | --- |
| Full backup | Export Full Backup → choose components → **Export ZIP**. |
| Restore | Import Full Backup → pick the ZIP → choose components → **Restore selected**. Items with the same ID are replaced, others are kept. |
| Copy preferences only | Export or Import Configuration: settings, layout and RegEx profiles. |
| Share one exam | Exam Library → select it → **Export Bank**. The other person imports the JSON file. It includes the answers. |
| Start empty | Back up first, close the page, delete or rename the DATA folder, then open the app and select the parent folder again. |

[↑ Back to contents](#hx-top)

<a name="hx-trouble"></a>

## 13. Troubleshooting

| Problem | What to try |
| --- | --- |
| Select folder is unavailable | Use desktop Edge or Chrome, or use a temporary workspace and export a backup. |
| My exams are missing | Click **Workspace…** and reconnect, or choose the folder that contains your DATA folder. |
| Import button is disabled | Read the messages in the import window. Fix the text or profile, then **Reprocess**. |
| “No selectable text” on a PDF | The PDF is scanned. Run OCR first. |
| Save to Library fails | The message names the question. Check its text, options, correct answer and targets. |
| Cannot select another choice | The question already has its required number. Unselect one first. |
| Clicking does not select | Click **↖ Select**. You may be in Highlight, Pencil, Eraser or Edit UI mode. |
| Show Answer or Calculator is missing | Check Settings → General. In Exam mode, Show Answer is also hidden when feedback is off. |
| Search tabs do not open | Allow pop-ups, or use the links in the search window. |
| No sound | Open **Voice**, click **Refresh voices** and **Test voice**, and check system volume. |
| Toolbar is mixed up | Settings → UI Layout → **Restore default layout**. |

[↑ Back to contents](#hx-top)
