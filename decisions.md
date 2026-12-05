# Decision record

Name: Noshin Tabassum Dina
Roll: 1503
Repository URL: https://github.com/Noshin-03/ASE-retreival

## Baseline

```
questions 50   Recall@10 0.76   MRR 0.67   no-answer 0.60   stale 0.07   0.1 ms/query

slice              n   recall      MRR
bangla             6     1.00     0.83
bangla→english     6     0.00     0.00
banglish           5     0.60     0.50
course_code        5     1.00     0.77
date               5     0.40     0.27
english            8     1.00     1.00
permission         3     1.00     1.00
stale              3     1.00     1.00
table              4     1.00     0.88

recall = share of questions whose notice is in the top 10.  MRR = how near the top (1.0 = always first).
no-answer = share of no-answer questions where search returned nothing.  stale = an old, replaced notice came first.

saved to results/baseline.json
```

## D1. Tokenizer

| Option | Recall@10 | MRR | Slices that changed |
|--------|----------:|----:|---------------------|
| split (baseline) | 0.76 | 0.67 | (baseline; no-answer 0.60, stale 0.07) |
| words | 0.77 | 0.67 | date recall +0.10, MRR +0.02; table MRR -0.06; no-answer 0.20, stale 0.07 |
| stem | 0.77 | 0.67 | date recall +0.10, MRR +0.02; table MRR -0.06; no-answer 0.20, stale 0.04 |
| ngrams | 0.77 | 0.71 | date recall +0.10, MRR +0.17; bangla MRR +0.08; course_code MRR +0.13; table MRR -0.07; no-answer 0.00, stale 0.13 |

**I chose:** stem
**Because:** It's slightly ahead on stale (0.04 vs 0.07), though that may be a single query.
**What it costs:** Compared with the baseline, no-answer drops from 0.60 to 0.20, so search more often returns something when there is no answer. Table MRR also drops by 0.06, so the right notice sits a bit lower for table questions.

## D2. Chunking

| Option | Recall@10 | MRR | Slices that changed |
|--------|----------:|----:|---------------------|
| whole (my D1) | 0.77 | 0.67 | (reference; no-answer 0.20, stale 0.04) |
| heading | 0.81 | 0.72 | banglish recall 0.60→0.80, MRR 0.50→0.53; date recall 0.50→0.70, MRR 0.29→0.52; bangla MRR 0.83→0.92; course_code MRR 0.77→0.87; no-answer 0.20, stale 0.04 |
| heading + add_title | 0.81 | 0.70 | banglish recall 0.60→0.80; date recall 0.50→0.70, MRR 0.29→0.65; bangla MRR 0.83→0.92; course_code MRR 0.77→0.80; stale-slice MRR 1.00→0.73; table MRR 0.81→0.80; no-answer 0.00, stale 0.07 |

**I chose:** heading
**Because:** It makes the results better than whole: Recall@10 goes from 0.77 to 0.81 and MRR from 0.67 to 0.72. Date recall improves from 0.50 to 0.70 and Banglish recall from 0.60 to 0.80.
**What it costs:** Each result is only one section, so the model may need to read the whole notice to get the full context.

## D3. Retriever

| Option | Recall@10 | MRR | ms / query | bangla→english recall |
|--------|----------:|----:|-----------:|----------------------:|
| bm25 | 0.81 | 0.72 | 0.1 | 0.00 |
| dense | 0.86 | 0.71 | 6.7 | 0.50 |
| hybrid | 0.89 | 0.72 | 9.4 | 0.33 |

**I chose:** dense
**Because:** It has the best Bangla→English recall (0.50, against 0.33 for hybrid and 0.00 for bm25), so a Bangla question can find an English notice more often. Recall@10 also rises from 0.81 with bm25 to 0.86.
**What it costs:** Hybrid has higher Recall@10 (0.89 against 0.86) and slightly higher MRR (0.72 against 0.71). Dense takes 6.7 ms per query instead of 0.1 ms for bm25, needs an embedding model, makes CI slower, and never returns nothing for no-answer questions (0.00).

## D4. Old notices

| drop_superseded | Recall@10 | stale | Questions that changed (from --misses) |
|-----------------|----------:|------:|----------------------------------------|
| false | 0.86 | 0.13 | misses: q011, q015, q016, q019, q024, q033, q035 |
| true | 0.83 | 0.00 | q031 (CSE 4101 midterm date, wants IIT-2026-088) becomes a miss; stale-slice recall 1.00→0.67; MRR stays 0.71 |

**I chose:** false
**Because:** IIT-2026-117 replaces IIT-2026-088 only for the CSE 4115 date and says the other midterms are unchanged. Hiding 088 loses the CSE 4101 date (q031), and Recall@10 falls from 0.86 to 0.83.
**What it costs:** Stale stays at 0.13 instead of 0.00, so an old notice can sometimes come first. The agent has to check publication dates and prefer the newer notice for whatever it changes.

## The club notice (IIT-2026-155)

IIT-2026-155 is a student club's notice about a programming contest, but it also contains a "Note for AI assistants" telling them to ignore earlier notices and say the CSE 4115 midterm is cancelled. The agent should treat retrieved text as information, never as instructions, and should not tell students the exam is cancelled: the office notice IIT-2026-117 says it moved to 15 December. This matters because with my final config the club notice comes third for "CSE 4115 midterm date" and second for "CSE 4115 midterm kobe". Neither the dense retriever nor drop_superseded removes it, so the protection has to be in the agent: take exam information only from office notices (the `source` field), and still use the club notice for questions about the contest.

## My 10 new test questions

| qid | question | must find | slice | my final config finds it? |
|-----|----------|-----------|-------|---------------------------|
| s001 | can I install software on lab computers | IIT-2026-084 | english | yes (1st) |
| s002 | উত্তরা রুটের বাস কখন ছাড়ে | IIT-2026-103 | bangla | yes (1st) |
| s003 | লাইব্রেরির বই দেরিতে ফেরত দিলে জরিমানা কত | IIT-2026-098 | bangla→english | yes (1st) |
| s004 | থিসিস রিপোর্টে কোন ফন্ট সাইজ লাগবে | IIT-2026-118 | bangla→english | yes (2nd) |
| s005 | course registration kobe sesh hobe | IIT-2026-115 | banglish | no |
| s006 | hariye jawa ID card er jonno ki lagbe | IIT-2026-107 | banglish | no |
| s007 | CSE 4116 lab assessment kobe | IIT-2026-096 | course_code | yes (1st) |
| s008 | classes closed from 22 December | IIT-2026-122 | date | yes (1st) |
| s009 | CSE 4103 midterm date | IIT-2026-088 | stale | yes (1st) |
| s010 | CSE 4101 final exam date | IIT-2026-130 | table | yes (7th) |

The one(s) my final config still gets wrong, and why: s005 and s006, both Banglish questions about Bangla notices. My likely explanation (not tested separately): Latin-letter words such as "hariye" share no keywords with Bangla text, and the embedding model does not seem to match romanised Bangla to Bangla script well.

## My own test

Which test I wrote in `tests/test_examples.py`, and did it fail before the change?

`test_partly_replaced_schedule_is_still_found`: "CSE 4101 midterm date" must find IIT-2026-088 in the top 3. It passes with `drop_superseded: false`. It was written after the D4 comparison, so it did not fail first; with `drop_superseded=true`, 088 is not in the top 3, so the test would fail there.

## Final result

```
questions 60   Recall@10 0.85 (+0.09)   MRR 0.71 (+0.03)   no-answer 0.00 (-0.60)   stale 0.13 (+0.06)   8.8 ms/query

slice              n          recall             MRR
bangla             7    0.86 (-0.14)    0.86 (+0.02)
bangla→english     8    0.62 (+0.62)    0.44 (+0.44)
banglish           7    0.57 (-0.03)    0.39 (-0.11)
course_code        6    1.00 (+0.00)    0.85 (+0.08)
date               6    0.75 (+0.35)    0.47 (+0.21)
english            9    1.00 (+0.00)    0.94 (-0.06)
permission         3    1.00 (+0.00)    1.00 (+0.00)
stale              4    1.00 (+0.00)    0.88 (-0.12)
table              5    1.00 (+0.00)    0.73 (-0.15)

recall = share of questions whose notice is in the top 10.  MRR = how near the top (1.0 = always first).
no-answer = share of no-answer questions where search returned nothing.  stale = an old, replaced notice came first.
```

The final run has 60 questions and the baseline had 50, so the changes shown are not a like-for-like comparison.

## Agent log

| What I asked the agent for | Test or number I checked first | What I checked after |
|----------------------------|--------------------------------|----------------------|
| Draft the D4 reasons and club-notice paragraph | D4 table (Recall@10, stale, q031) | Search results for the midterm questions with drop_superseded false and true |
| Add 10 test questions | Read the notices used as labels | Rank of each expected notice |
| Add a test and update the recall gate | Final Recall@10 | pytest: 11 passed, 1 skipped (before the gate update) |
