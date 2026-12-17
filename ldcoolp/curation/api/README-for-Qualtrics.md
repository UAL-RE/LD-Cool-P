# The Qualtrics Survey Setup

The Qualtrics survey architecture consists of two primary forms: the **Deposit Agreement (DA) Form** and the **README Form**. Both forms should follow a parse-able structure to be used by the program, including embedded data, question types, question labels, question names, question texts, etc.

> Note that: Multiple choice questions and multiple form field questions have different data structures in the API response and need to be parsed differently.

## 1. Deposit Agreement (DA) Form

The Deposit Agreement form is separated into 3 sequential blocks:

1. **General Questions**
2. **Research Compliance Questions**
3. **Deposit Agreement Terms** (with Signature)

### Structure & Labeling Conventions

* Each question is structured with a **question label** acting as a comma-separated string (e.g., `Question` or `Question,CorrAuthor`) for programmatic parsing. **Note:** Labels are subject to Qualtrics' **100-character limit**.
* Section header questions are labeled with `SectionHeader`.
* User input questions are labeled with `Question` followed by additional comma-separated values up to the limit.
* Descriptive questions (containing no user input) are labeled with `Info`.
* The DA form requires fetching both **questions and user answers**.
* **Multiple-Choice Recode Values:** It is highly recommended to force the `recode` values of multiple-choice questions to a sequence of `0, 1, 2, ..., n`. Otherwise, mapping questions to their original options and selected answers becomes challenging.

## 2. README Form

The README form is separated into 2 sequential blocks:

1. **General Info** (title, preferred citation, summary)
2. **Additional Info** (files, materials, contributors, additional notes)

### Structure & Labeling Conventions

* The README form does not mirror the DA form structure, though it also uses semantic question labels such as `Info`, `DefaultInfo`, `PreferredCitation`, `Summary`, etc.
* Unlike the Deposit Agreement form, the README form requires only the **user responses** (excluding the survey question text).
* Most questions are optional because Embedded Data contains pre-populated user responses. The questions allow the user to verify the pre-populated answers and modify them if required.

## Embedded Data Setup

Both forms share the same Embedded Data configuration:

* Form links are generated following the Qualtrics `QEED_` structure to pass Base64 URL-encoded parameters.
* Set the Embedded Data variables in the **Survey Flow** tab at the start of the flow or before any block of questions using them.
* **Note:** Be careful not to overwrite embedded variables reserved by Qualtrics (e.g., `SurveyId`, `ResponseId`, etc.).

## Question Formatting

Qualtrics offers enriched HTML code structure supporting inline styles as well as separate CSS scripts. However, the currently used Python `fpdf2` module supports only basic rendering from HTML (used for Deposit Agreement PDF generation). The full HTML5 specification is not supported, and neither is CSS (see [Supported HTML features](https://py-pdf.github.io/fpdf2/HTML.html) for details).

For simplicity, use only the necessary tags for headings, font weights, slanted/italic text, underline, links, line-breaks, etc., and limit the use of inline styles where possible.

## Question Automation Logics

Qualtrics supports JavaScript over structured questions to connect custom scripts for automating, rendering, and improving user experience in the form.

Scripts are highly customizable as needed and can be placed on any question block. However, it is highly suggested to attach the scripts to the **triggering questions** (e.g., when a YES/NO question executes a script to modify another question, place the script on the YES/NO question; similarly, place Corresponding Author automation on `QID6`).

> **Automation Visibility Notice:** You must verify that any automated values are **visible to the user**. If a question and its answer are hidden from the user, the Qualtrics API cannot fetch its answer even if it was auto-populated from a known value.

## Question Order

Qualtrics assigns a unique question ID to each question, usually in the format `QID#`. If questions are re-ordered, the API-generated survey response has no native way to identify the question order.

**Compulsory Pre-Publishing Step:** Every time before publishing either survey, use the `Tools` dropdown to **`Auto-number questions`** → **`Sequential`** (`Q1, Q2, ..., Qn`). This ensures the parser can sort responses properly and the PDF generator renders questions in the correct order.

### Related Qualtrics API docs and response data structures

* [Get Survey](https://api.qualtrics.com/73d7e07ec68b2-get-survey)
* [Retrieve a Survey Response](https://api.qualtrics.com/1179a68b7183c-retrieve-a-survey-response)
* [Start Response Export](https://api.qualtrics.com/6b00592b9c013-start-response-export)
* [Get Response Export Progress](https://api.qualtrics.com/37e6a66f74ab4-get-response-export-progress)
* [Get Response Export File](https://api.qualtrics.com/41296b6f2e828-get-response-export-file)
