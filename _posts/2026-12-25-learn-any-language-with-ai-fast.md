---
layout: post
title: "Learn Any Language With AI, Fast"
date: 2026-12-25
topic: "Learning systems"
image: /assets/images/learn-any-language-with-ai-fast.webp
image_alt: "A phone showing a small illustrated story, word cards marked with dots, and a weekly planner, joined in a loop by arrows"
---

I had a plan for learning Korean, and on paper it was a good one. Every week an AI wrote me a set of cards, a dialogue, and a prompt to paste into a chat for speaking practice. After seven weeks I checked the log. Six of the seven were blank.

The material was fine. Using it was the problem. The cards were in a note, the conversation was in a chat app, and the record of how it went was a form I had to fill in at the end of the day. That's three places to go, and the last one ran on discipline.

So I replaced the plan with a small app on my phone, built as a Claude artifact, and handed the weekly planning to an AI that reads what I did there. This post covers how it works, what the first two weeks of results showed, what I changed because of them, and how to get one for any language. You can [try a sample week](/assets/apps/story-first.html) in the browser now, and [section 6](#make-one) shows how to make your own.

About the word "fast". Fifteen minutes a day won't make anyone fluent in a month, and I have no numbers that say it will. What got fast is everything around the learning. A week of lessons at my level takes a few minutes to write, a word I miss comes back within the week, and what I got wrong this week decides what I practice next week.

- [The loop](#loop)
- [Story first, rule after](#story-first)
- [What the results showed](#results)
- [What I changed after using it](#changes)
- [What I threw out](#removed)
- [Make one for any language](#make-one)
- [The planner's instructions](#mandate)
- [What it needs](#needs)
- [Where to be careful](#careful)
- [End state](#end-state)

---

## 1. The loop {#loop}

There are three parts, and each has one job.

1. **The app** is where practice happens. It plays the stories, asks the questions, checks the answers, and writes down the result without being asked.
2. **The content** is plain data: this week's stories, words, questions, and word roots. The app reads it and shows it.
3. **The coach** is a scheduled AI task with a written mandate. Once a week it reads the results, decides what to change, writes the next week, and loads it.

```
practice -> results -> one change -> next week's stories -> practice
```

The coach works like the reviewers in [the review-council post]({% post_url 2026-08-29-recurring-review-council-async-flag-protocol %}): a mandate it reads on every run, a narrow scope, and a list of things it never does. The most useful line on that list is that it can write content but can't touch the app's code. A bad week of stories costs me a week. A bad code change on an unattended run could cost me the app.

Recording the result inside the practice is what fixed the blank log. There's no form anymore. Finishing a story is the log entry.

## 2. Story first, rule after {#story-first}

The daily core is fifteen minutes: one story and one short review. A story has four steps.

1. **Watch it.** Eight to ten lines, played with a simple animated scene for each one, with the text off.
2. **Read along.** Tap any word for its meaning, its parts, and where it comes from. Read a line aloud and the phone reports whether it understood.
3. **Answer questions about it**, in the language.
4. **Read the rule.** Two or three sentences on the pattern I've by now seen a dozen times.

Putting the rule last was the biggest change from the old plan, which explained first and practiced second. By the time the explanation shows up, it's explaining something I've already noticed.

The stories aim for about 90% words I know and 10% I don't. Most research asks for more than that, [95 to 98% known words](https://www.cambridge.org/core/product/1D217A56A2E0056E67802A6A8360FDDE/core-reader) before comprehension is adequate. A [recent replication](https://nflrc.hawaii.edu/rfl/item-detail/654) of the best-known study, with advanced learners, found no significant difference between 90, 95, and 98%. Pictures and tap-to-translate make 90% workable for me. If a story feels like decoding, go higher.

For that target to mean anything, the app has to know which words I know. Every word I tap joins a study list and carries up to five dots. A right answer adds one. A miss or a look-up removes one. Each word can move only once a day, so I can't cram it to the top. A word that's right again sixteen days after its fifth dot counts as learned.

## 3. What the results showed {#results}

I used it on every one of the first thirteen days, after seven weeks with almost nothing logged. The scores were more interesting than the streak:

| Practice | Right answers |
|---|---|
| Questions about the story | 97% (74 of 76) |
| Daily review | 93% (256 of 275) |
| Working out words from their roots | 72% (23 of 32) |
| Answering a spoken question | 70% (73 of 104) |

If I had measured only the first two rows, I would have concluded that I was ready for harder stories. The last row says otherwise. I can follow a conversation I couldn't have held.

That gap is why the coach weighs speaking above quiz scores, and why the app now makes me produce words instead of picking them from a list. There's [good evidence](https://pubmed.ncbi.nlm.nih.gov/18276894/) for this outside my own numbers. In a well-known vocabulary study, students who kept testing themselves on words they had already learned remembered far more of them later. Going over the same words again without a test gained them nothing.

Thirteen days is also not very long. It shows that I'll use the thing while it's new. It doesn't show that I'll speak Korean. No word has reached the learned list yet, and by design none could have, since that takes at least three weeks.

## 4. What I changed after using it {#changes}

Almost every improvement came from a specific annoyance.

| What I noticed | What changed |
|---|---|
| The quiz said I knew words I couldn't say | From three dots on, a word has to be said or typed into a real sentence |
| A wrong answer passed because it looked close | Answers are judged on meaning, not on similarity |
| I said "three" correctly and was marked wrong | Speech recognition writes digits, so digits now count |
| I could tap words in stories but nowhere else | Any word on any screen can be tapped |
| The root quiz explained the root and nothing else | It now explains the whole word, plus other words built from its other half |
| In chat practice I could tap a reply without saying anything | It offers three proper replies, and I have to say or type one |

The second row is my favorite bug. One of my answers came out a single syllable wrong, which turned a sensible sentence into one about a mirror. The app compared the spelling, decided that was close enough, and passed it. Now an exact match passes, and anything else goes to an AI that reads it for meaning and can fail it.

The roots turned out to be the part I enjoy most. In Korean a single syllable such as *hak* (learn) opens school, student, university, science, and literature. Learning one root and meeting five words feels very different from learning five words. It works in other languages too: Spanish *-ería* turns bread into a bakery, a book into a bookshop, and a shoe into a shoe shop.

## 5. What I threw out {#removed}

- **The weekly mission.** "Go and order something in the language." It sounded like the most valuable part of the plan. After a week it was the least useful part, so it went.
- **Copy-paste chat prompts.** Every extra app between me and the practice was another place to stop.
- **Similarity scores.** Close enough isn't a useful idea in a language where one syllable changes the noun.
- **Themes based on my week.** Lessons used to follow whatever was on my calendar. Now they follow a fixed list of everyday tasks: plans, shopping, getting around, health, phone calls, home, services, problems.

The pull in the other direction is strong. Every good idea wants to be a new button, and after two weeks I had more buttons than I wanted. The home screen now leads with two things, the story and the review. Everything else sits below them and is optional.

## 6. Make one for any language {#make-one}

[Story First](https://claude.ai/artifact/SQetrQ5JLBR8F1YxbBsim7) is the same tool with nothing of mine in it. It runs inside Claude, on your own account. It opens with a sample week in Spanish and one in Korean, so you can see how it feels first.

1. **Make your copy.** Open it, sign in, and choose **Duplicate**. The copy is private to you, and everything below happens there.
2. **Say what you want.** Pick one of about 45 languages or type another, choose your level, and write what you want to be able to do, such as "get by on my own: shops, trains, the doctor".
3. **Let Claude plan the path and write the week.** It turns your goal into eight steps, each one a real situation with the one pattern it needs. Then it writes the first week: the words, the stories, and the questions. The page checks all of it before loading: missing meanings, words that don't appear in their line, a story with no questions.
4. **Practice for a week.** One story and one review a day. Say each line of the story back, and Claude tells you which words didn't come across. When you answer a question out loud, it decides whether the meaning did. Once a week there's a role-play, where Claude is the baker and you have to leave with the bread.
5. **Plan the next week.** It's the same button, but now it reads your results: the words you know, the words you keep missing, and the one change that follows from them. If the week worked, you move to the next step on the path. If it didn't, you stay. You can also tap any step to do it next.

The copy is yours in the full sense. If you want it to do something differently, ask Claude to change it.

Underneath, a week is plain data that you can read, save, and edit. One line of a story looks like this:

```json
{
  "who": "Ana",
  "t": "Quiero un café con leche, por favor.",
  "tr": "I'd like a coffee with milk, please.",
  "w": ["Quiero=querer", "un", "café", "con", "leche", "por favor"],
  "show": "cup"
}
```

The `w` list does most of the work. It links each word in the sentence to its dictionary form, and that's what makes every word tappable and every result countable. It's also what lets this work for languages written without spaces, since the AI marks where the words are.

The pictures come from a kit of about 50 places, 40 people and animals, and 80 objects that the page draws itself. Most of the time the AI only names them (`"place": "cafe"`), and the shop signs appear in the language you're learning.

When a story needs something the kit doesn't have, Claude draws it, within limits. It has to look for the closest match first, it can add at most two drawings a week, and it gets two tries before the story goes back to the closest match. You see each new drawing before the week starts, with one question: could someone who has never seen it say what it is? The ones that pass stay in your kit for later weeks. You can also ask for a drawing yourself, under Settings.

Those instructions, and the ones for planning lessons, are written at the top of the page's source. Claude finds them there when you ask it to change your copy.

## 7. The planner's instructions {#mandate}

In the shared version, planning the week is a button. My own copy doesn't wait for one, because a scheduled task does it. This is that task's mandate, cut down to its rules and with everything specific to me removed:

```
Goal: <what I want to be able to do, and by when>
Path: <eight situations, easiest first, one new pattern each>
Time: 15 minutes a day. Never plan more than that.

Read first: last week's results.
Decide one change:
  practiced 2 days or fewer    same week again, fewer new words
  story questions under 75%    shorter lines, same pattern
  speaking under 70%           same pattern, new stories, more questions
  otherwise                    next step on the path

Write: stories (about 90% known words), questions, word roots,
       and one role-play.
Check: every word has a meaning, every question can be answered
       from its story, no etymology you aren't sure of.
Never: change the app, edit my results, or add a new kind of
       exercise without asking.
Report: what changed and why, in three lines.
```

The first rule matters most. The natural reaction to a bad week is to add work to catch up, and it's the wrong one. Someone who managed two days won't manage seven because the plan got longer.

The button applies the same rules. It works out the change, and whether you move on, from your results before Claude writes anything.

## 8. What it needs {#needs}

- **A Claude account.** Writing a week, checking an answer, and doing a role-play all count toward your own usage. I built it on a paid plan and haven't tried it on a free one.
- **A few minutes a week for the writing.** The page has to stay open while Claude writes the stories.
- **A microphone.** In Chrome, in Edge, and in the Claude desktop app the page listens by itself. In the Claude phone apps it can't, so you speak through the microphone on your keyboard instead. Either way, Claude grades the words that were recognized, not the sound of your voice.
- **Nothing for storage.** Progress is saved with your account and private to you. There's a button to save a copy as well.

If you don't use Claude, the [sample page](/assets/apps/story-first.html) can still do the loop by hand. It writes the prompt, you paste it into whichever AI you use, and you paste the answer back.

## 9. Where to be careful {#careful}

**The AI will write lines nobody would say.** It's told to pick a simpler sentence whenever it isn't sure, and that helps without solving it. Show one story from your first week to someone who speaks the language, or ask a second AI to proofread it.

**It will also invent etymologies.** A made-up word origin is easy to remember, which is exactly what makes it harmful. The prompt says to leave a root out unless it's well established. For Korean I also checked roots against a dictionary.

**Don't let it grade its own work.** Ask an AI whether the stories it just wrote are at the right level and it will say yes. Mine has to count the known words with a script and report the figure. Anything a script can measure, a script should.

**Expect the first week to be wrong.** The level will be off and the topic may be dull. That's what the results are for.

## End state {#end-state}

- One place to practice, and finishing an exercise is what records it.
- A daily core of one story and one review, with everything else optional.
- Rules explained after the story that uses them.
- Words that have to be produced before they count, with one step up or down per day.
- A weekly planner that reads results, changes one thing, and never adds work after a bad week.
- Content kept as data, drawings included, so next week's lesson can't break the app.
- A [version you can copy](https://claude.ai/artifact/SQetrQ5JLBR8F1YxbBsim7) with none of my material in it. Pick a language, and it asks for the rest.

I set out to write a better study plan. The plan turned out to matter less than having something at the other end that notices whether I did it. Any language will do for that, and so will most subjects.
