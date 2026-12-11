# Noun Trainer

A Latin noun trainer for CE Latin Levels 1 to 3, the partner to [Verb Builder](https://je2950.github.io/verbbuilder/). It covers all 116 nouns on the ISEB prescribed vocabulary lists (Classics syllabus V7.1, Appendix I), each at the level where the syllabus prescribes it: 1st and 2nd declension from Level 1, 3rd declension from Level 2 and 5th declension at Level 3.

Live at https://je2950.github.io/nountrainer/

## Modes

- **Sort**: drag each noun into its declension box, or switch to sorting by gender.
- **Build**: snap a stem brick (from the genitive) and a case ending brick together to make the form asked for. Ø stands for no ending, as in nominative *rex*. Hints come in three steps, and wrong bricks are marked in red.
- **Quiz**: rounds of 10 questions: Latin to English, English to Latin, and naming the case and number. Multiple choice and typed answers. Forms that could be more than one case (*puellae*, *rebus*) accept every correct reading.
- **Gym**: quick-fire activities modelled on Language Gym: Decline (type the form), Gapped tables (from memory or with a word bank), Pick the ending, Match up (meanings, and forms to every case they could be), One of three, Anagram, Beat the Robot and Boxing. Three sentence games combine nouns with prescribed verbs: Rock Climbing and Trapdoor (build *agricola puellam laudat* one word at a time, choosing the right case and verb form) and Break the Flow (put the word breaks back into a run-together sentence).
- **Worksheets**: printable A4 worksheets from the same filters. Choose a random mix or tick the activities you want, set the number of questions, and print or save as PDF. An answer key prints on its own page. Paper-only activities: sorting into declensions or genders, translating forms or sentences into English, and naming the case.

All the modes share the level and declension filters. Untick "Include 2nd decl. neuters" to practise *servus*, *puer* and *ager* before meeting *bellum*. Levels are cumulative (Level 2 includes Level 1); tick "New at this level only" to practise just the nouns added at that level. Build and Quiz also filter by case and number.

Touch screens can drag too: bricks lift as soon as you move them, and noun cards lift after a short press and hold.

Nouns left out on purpose: *nemo* and *nihil* (they don't decline like ordinary nouns) and *coniunx* (in Prep School Latin but not prescribed). 4th declension nouns are Scholarship only.

## Editing

`gym.js` and `worksheet.js` are shared with the Verb Builder: if you change either, copy it to both repos.


The nouns are the `NOUNS_DB` array in `index.html`. Each line gives the nominative, genitive, declension, gender, level and meanings, plus flags for singular-only or plural-only nouns and 3rd declension i-stems.

After adding Tailwind classes, rebuild the CSS:

```
npx tailwindcss@3 -i in.css -o tailwind.css --minify   # scans index.html, gym.js and worksheet.js
```
