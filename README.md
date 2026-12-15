# Math Lab

Math Lab is a practice app for iPad and laptop. Open the app using the site address shown under **Settings → Pages** in this repository.

## Question banks

| Tab | Bank | Questions |
| --- | --- | ---: |
| Math Practice | Grade 7 Proportional Relationships and Percentages | 100 |
| Math Practice | Grade 7 Percent Challenge | 15 |
| Science Practice | Grade 6 Dragon Genetics and Genomics | 32 |

The science bank includes 20 multiple choice and 12 short written questions. Its fictional dragon examples cover alleles, inherited traits, and Punnett squares.

## How to practice

1. Choose **Math Practice** or **Science Practice**.
2. Select a question bank and, if you like, a topic.
3. Enter or select your answer and tap **Check answer**.

The app grades numeric and multiple choice answers automatically. For a short written question, compare your response with the sample, then tap **I got it** or **Needs practice** to save your result.

## Progress and offline use

Each bank has its own progress, missed questions, and dated answer history. Use **Practice again** to retry a missed question, **Export history** to download your answer log, or **Reset progress** to clear the selected bank’s records.

Progress is saved in the browser on the device you use. If you switch from your iPad to your laptop, each will have its own progress. Open a question bank while online before using it offline.

## Update a question bank

1. Select the bank and open **Question bank** to edit it. To create another bank, first open the subject tab where it belongs, then choose **Question bank → Add bank from JSON**.
2. Choose **Export selected bank** and commit the downloaded JSON file to the repository root. For a new bank, also choose **Export banks.json** and commit that file.
3. After GitHub Pages deploys, open the app and choose **Check for updates** to load the published questions.

Each bank file contains a `questions` array. Each question needs a unique `id`, a `topic`, a `prompt`, and an `explanation`.

| Answer format | Required fields |
| --- | --- |
| Numeric | `answer` as a number |
| Multiple choice | `"type": "multiple_choice"`, `options` with 2–8 choices, and `correct_option` with `0` for the first choice |
| Short written | `"type": "short_text"` and `sample_answer` |

Each entry in `banks.json` has an `id`, a `title`, and a `file`. Set `"subject": "science"` for banks that belong under **Science Practice**. Other banks appear under **Math Practice**.

Published question banks are public. Keep student names and responses out of the repository.
