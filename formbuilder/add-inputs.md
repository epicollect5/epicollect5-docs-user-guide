# Add Questions

Questions can be dragged from the left column into the middle one. A preview overlay will show you where the question will be placed.

Questions in the middle column can be reordered by dragging them above or below other questions.

Notice the indicator icon on the right of each question:

* A green check: the question is **valid**
* A yellow warning sign: the question is **invalid**
* A down arrow: the question has some **jumps** set

![](../.gitbook/assets/add-inputs-1.png)

Once a question gets selected (clicking on it also gives it a purple colour), its settings panel appear on the right, divided into:

* Properties
* Advanced
* Jumps

## Properties

![](../.gitbook/assets/add-inputs-properties-panel.png)

Here is where the basic properties for a question get set.

### Question Text

The **question** text is always set here.

Just type your question, and you are good to go. You **MUST** have some text set for each question, or the question will be invalid.

{% hint style="warning" %}
A project can be saved only when **ALL** its questions are valid.
{% endhint %}

On this panel, you also have the option to set a question as:

### Required

The answer is required to proceed with the form.

### Title

The answer will be used to identify a single entry when viewing the entries on a device or on the server **(**[**Read title section for more info**](title.md)**)**

{% hint style="info" %}
If the question is of type README\_,\_ you can only specify some text to be shown, and basic formatting is available
{% endhint %}

{% hint style="info" %}
If the question is of type RADIO\_,\_ DROPDOWN\_,\_ or CHECKBOX, you can list all the possible answers here as well. Just click on "Add Answer" and modify the placeholder text with anything you want. You **MUST** have at least one possible answer set.
{% endhint %}

{% hint style="info" %}
For LOCATION, PHOTO, AUDIO, VIDEO, BRANCH, and GROUP, you can only specify the question text.
{% endhint %}

## Advanced

![](../.gitbook/assets/add-inputs-advanced-panel.png)

Advanced settings depend on the question types. If the question has no advanced settings, the tab will be disabled.

### Initial Answer (default answer)

The input field on the device will be pre-filled with the value set here; think of it as a default answer.

### Regex

The answer MUST match a regular expression. A regular expression (regex) is a special text string for describing a search pattern. You can think of regular expressions as wildcards.\
You are probably familiar with wildcard notations such as `*.txt` to find all text files in a file manager. The regex equivalent is `.*\.txt` **(**[**What is a regex?**](https://en.wikipedia.org/wiki/Regular_expression)**)**\
\
When a project is added or updated, the app compiles every question regex on the device with a **PCRE2 engine (WebAssembly)**. A pattern must compile cleanly before the project can be used. This guarantees that PCRE-only syntax — possessive quantifiers (`^[0-9]{3}+$`), atomic groups (`(?>...)`), inline modifiers (`(?i)`), named groups (`(?P<name>)`), conditionals, branch resets, recursion/subroutines (`(?R)`, `(?1)`, `(?&name)`), `(?(DEFINE))`, backtracking verbs, callouts — is accepted, instead of being rejected the way JavaScript's `RegExp` would reject it.

If a pattern does not compile, the app refuses the project and shows:

{% hint style="danger" %}
**Error** — _The regular expression is invalid or malformed._

`"Question title" (pattern)`
{% endhint %}

Common causes:

* Unclosed group: `(`, `((a)`
* Unclosed character class: `[a-`, `[0-9`
* Invalid quantifier range: `a{2,1}` (min greater than max)
* Stray or unescaped metacharacter: `\`, `*`, `+`, `?` in the wrong position
* Mismatched parentheses or brackets

**How to fix:** correct the pattern in the formbuilder, re-publish the project, then re-add / update it in the app. On an **update**, the app refuses the new structure before replacing the installed one, so the previous structure, entries and media are preserved.

#### Engine could not be checked (unverifiable) <a href="#engine-could-not-be-checked-unverifiable" id="engine-could-not-be-checked-unverifiable"></a>

On the rare occasion the PCRE2 engine cannot be loaded on a supported device, the app refuses the project as **unverifiable** instead:

> _This project cannot be added/updated/opened because its regular expressions could not be checked on this device. Please retry, or try another device._

This is a device-side failure, not a broken pattern. Retry, or try another device. A genuinely malformed pattern always takes precedence over an unverifiable one in the same project.

### Double Entry

**Require double entry verification:** two identical answers must be provided to proceed. It is useful for confirmation, like a code or an email.

### Uniqueness

**Make answer unique (form OR hierarchy):** the answer must be unique. You can select if you like to have it unique for any entries belonging to a form or just for the children of a particular entry (hierarchy). More on [**uniqueness.**](uniqueness.md)

### **Date & Time**

For DATE and TIME questions, **a selection of date or time format is available**. You also have the option to set the current date or time when the question is shown on the screen ("_Set initial answer to current date_" checkbox).

![](<../.gitbook/assets/add-inputs-advanced-date-panel (1).png>)

### Numeric (Integer or Decimal)

NUMERIC questions: a **min** and **max** value can be set. Also, there is the option for the question to be **decimal** (float) or **integer.**\\

![](../.gitbook/assets/add-inputs-advanced-numeric-panel.png)

## Jumps

![](../.gitbook/assets/add-inputs-jump-panel.png)

Jumps are a way to set up conditional logic on your questionnaire.

Jumps allow you to define that, based on the choice made by a user, they will 'jump' **forward** in a form to a question further along in the questionnaire or carry on to the next question. For example, if for question one in a form, the user selects choice one in the dropdown, jump them forward to question five, else continue on to question two.

Single or multiple jumps can be defined for a particular form input and can jump forward to any kind of form field (text or media) or to the end of a form. [**More on jumps**](jumps.md)**.**
