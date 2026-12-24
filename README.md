# 🎯 Fresh Job Hunter

**Answer the boring questions once. Say how many jobs you want. Watch your own Chrome apply to them.**

You know the routine. Find a job, open the form, type your name, your notice period, your college, your address. Next job: type it all
again. By the fifth form you are tired, and by the tenth you have stopped reading the job descriptions.

Fresh Job Hunter is a skill for [Claude](https://claude.com) that takes over the typing. It looks for jobs posted in the last few days,
**reads each one properly**, shows you only the real matches, and after one "yes" fills in and submits the applications in front of you.

```
You:     /fresh-job-hunter apply to 10 jobs

Claude:  Checked 46 listings. 31 did not fit, 6 were closed or old.
         Here are 9 real matches. Apply to all, or skip any?

You:     skip number 4, go

Claude:  Sent: 5.  Waiting for you: 3 open tabs
           • Company A   needs a password
           • Company B   has a CAPTCHA
           • Company C   needs your resume uploaded
```
<sub>An illustration of how a run goes, not a real result.</sub>

## What happens, start to finish

```mermaid
flowchart TD
    A["You: apply to 10 jobs"] --> B{"First time?"}
    B -- yes --> C["One set of questions<br/>saved for next time"]
    B -- no --> D["Search job boards<br/>and company career pages"]
    C --> D
    D --> E["Open and read every job"]
    E --> F{"Real match?"}
    F -- no --> G["Dropped, with the reason"]
    F -- yes --> H["One list, one yes from you"]
    H --> I["Fill and submit, job after job"]
    I --> J{"Password, CAPTCHA<br/>or upload?"}
    J -- no --> K["Submitted and confirmed"]
    J -- yes --> L["Tab stays open for you<br/>next job starts in a new tab"]
    K --> M["Tracker and report"]
    L --> M
```

1. **It gets to know you, once.** Every question comes together, the first time only. After that it reads your saved answers.
2. **It searches where fresh jobs are.** Job boards in your own Chrome, plus company career pages.
3. **It reads before it suggests.** Skills, years, level, location, posting date. A job it has not read never reaches your list.
4. **You say yes once.** You see the list and strike out what you don't want. It does not ask again between jobs.
5. **It applies.** Forms, dropdowns, screening questions, and a short cover letter when a form has room for one.
6. **It leaves you a tidy finish.** What was sent, what waits for you, what was skipped and why, and a tracker file.

## You choose how many

| Say this | What it does |
|---|---|
| `/fresh-job-hunter apply to 5 jobs` | up to 5 applications |
| `/fresh-job-hunter apply to 20 remote jobs from the last 24 hours` | up to 20, only very fresh ones |
| `/fresh-job-hunter only show me the list` | searches and checks, sends nothing |
| `/fresh-job-hunter fill 5 but let me press submit` | fills the forms, you send them |
| `I'm done with the tabs, continue` | finishes the applications that were waiting |

Your number is a **limit, not a target**. Ask for 20 on a day with 8 good matches and you get 8. Start with 3 to 5 to see how it works.
If you give no number, it asks the first time and uses 10 after that. "Fresh" means posted in the last 24 hours to 7 days unless you say otherwise.

## Where it looks

- **Job boards:** Indeed, Naukri, Instahyre, Foundit, Cutshort, Hirist, Wellfound, Glassdoor and Shine, or the ones you name. LinkedIn only if
  you turn it on.
- **Company career pages:** 8 to 10 companies per run that are likely to hire for your role in your places.

## What it will not do

- **Guess.** Pay, notice period, visa status, experience and skills come from your answers. If you have not answered it, it asks.
- **Overwrite** something you already typed into a form.
- **Apply twice.** It checks the tracker before each application.
- **Sign you up for extras.** It ticks only the consent boxes an application needs, not marketing, "follow company" or job alerts.
- **Call it sent too early.** An application counts only when the confirmation has been seen.

## When it waits for you

It keeps going by itself except at the points that should be yours. There it **leaves the tab open exactly as it is** and starts the next
job in a new one, so one blocked form never holds up the rest.

| It meets | What it does | What you do |
|---|---|---|
| Password or new account | fills the ordinary fields, leaves the password empty | type the password |
| CAPTCHA, one-time code | does not touch it | solve it |
| Resume upload from your computer | leaves the tab at the upload, unless the site can take it from your Google Drive | choose the file |
| A question you have not answered before | collects it and asks at the end | answer once, it is remembered |
| Payment, bank or ID details | stops and warns you | usually: walk away |

Then say **"done, continue"** and it finishes those tabs.

## What it asks the first time

Keep your resume open and set aside about ten minutes.

- **The job you want:** roles, seniority, skills and years, locations, deal-breakers
- **Work:** current employer, notice period, current and expected pay
- **Eligibility:** citizenship, right to work, visa sponsorship
- **You:** contact details, address, education, languages, LinkedIn, website, GitHub
- **Diversity questions:** optional. "Prefer not to say" is the default
- **LinkedIn:** whether to use it at all ([read this first](#please-read-before-you-start))

## What you need

| | |
|---|---|
| **A paid Claude plan** | Pro is enough to start. Claude in Chrome is not available on the free plan. |
| **Google Chrome on a computer** | Other browsers and phones are not supported. |
| **The Claude in Chrome extension** | From the Chrome Web Store, signed in with the same Claude account. [Official guide](https://support.claude.com/en/articles/12012173) |
| **The Claude app or Claude Code** | Either works. |
| **Your resume** | PDF or Word. |
| **Your job sites signed in** | In Chrome, by you. Signed-out sites are searched too, but show less. |

No API key, no server and nothing else to buy.

## Install

### Claude app
1. On this page press **Code → Download ZIP** and unzip it.
2. Rename the folder from `fresh-job-hunter-main` to `fresh-job-hunter` and zip that folder again.
3. In Claude open [claude.ai/plugins](https://claude.ai/plugins), press **Add → Upload plugin** and choose the ZIP. (If your sidebar still says
   *Customize*: **Skills → + → Create skill → Upload a skill**.)
4. If skills do not run, turn on **code execution and file creation** in **Settings → Capabilities**.
5. Connect Claude in Chrome and say `/fresh-job-hunter apply to 3 jobs`.

### Claude Code
```bash
git clone https://github.com/PratyushSingh06051998/fresh-job-hunter ~/.claude/skills/fresh-job-hunter
mkdir -p ~/job-hunt && cd ~/job-hunt     # put your resume here
claude --chrome
```
Then type `/fresh-job-hunter apply to 3 jobs`. Always start from the same folder: your saved answers and tracker live there.

## Tokens and usage

There is no separate bill: it uses your Claude plan's normal limits, which are shared with your other chats. Browser work uses them
**faster than ordinary chat**, because Claude has to read every page it opens.

| Step | How heavy | Why |
|---|---|---|
| Loading the skill and your answers | very light | about 2,000 to 4,000 tokens |
| Searching the boards | medium | long result pages |
| Reading each job | medium, **per job** | the full description is read |
| Filling a short form | medium | one or two pages |
| Filling a long company form | **heaviest** | many pages, dropdowns and checks |

These are descriptions, not benchmarks: the total depends on the sites. To keep it low, ask for fewer jobs, name fewer boards, and be
exact about role and location. If you reach your limit, continue later with "continue from the tracker".

## What it uses inside

- **[`SKILL.md`](SKILL.md)** is the whole thing: plain instructions you can read in five minutes. There is no hidden code.
- **Claude in Chrome** clicks and types in your browser.
- **`job-profile.md`** holds your answers and **`job-tracker.csv`** what was sent, both in your folder. Without a folder, Claude can offer
  to keep your answers in its memory instead.

The tracker has the date, company, role, job ID, source, location, posted date, link, status and notes. Status is *Applied*, *Needs you* or
*Skipped*, with the reason. Prefer Excel? Ask for `.xlsx`.

## Make it yours

Open `job-profile.md` and change any answer. Or say it: *"never apply to staffing agencies"*, *"add this company's career page"*, *"always let me
press submit"*. To change the rules for good, edit `SKILL.md`. The default boards lean towards India; name your own and it uses those.

## Please read before you start

- **LinkedIn does not permit tools that automate activity on its site,** and says members who use them risk having their
  [accounts restricted or shut down](https://www.linkedin.com/help/linkedin/answer/a1341387). So LinkedIn is **off** unless you turn it on.
  Other sites may have similar rules. The choice and the risk are yours.
- **These go out in your name.** Read the list before saying yes, and check the first few forms.
- **Your answers are private data.** What goes into a form goes to that employer, and Claude processes what it reads and types. Never put
  `job-profile.md` in a public place. This repo's `.gitignore` leaves it out.
- **It never asks for your password.** Don't type one in the chat.
- **No promises about interviews.** It saves you the typing. The resume still has to do its job.

## If something goes wrong

| Problem | Try |
|---|---|
| "Chrome is not connected" | Same Claude account in the extension? Restart Chrome, then Claude. |
| It cannot act on a site | Allow that site in the extension's permissions. |
| It asks the questions again | You started in another folder. Go back to the one with `job-profile.md`. |
| Very few matches | Widen locations, or the window: "up to 14 days old". |

## Update or remove

- **Claude Code:** `git -C ~/.claude/skills/fresh-job-hunter pull` updates it. To remove it: `rm -rf ~/.claude/skills/fresh-job-hunter`
- **Claude app:** remove the old upload under your plugins, then upload the new ZIP.

Your answers and tracker are in your own job folder, so neither step touches them.

## License

[MIT](LICENSE). Use it, change it, share it. Not affiliated with Anthropic, LinkedIn or any job board.

**Got an interview out of it? Give it a ⭐ and tell someone who is still typing their address into form number eleven.**
