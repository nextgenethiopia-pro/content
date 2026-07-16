# ACADIA Content Repository

This repository holds ACADIA's **educational content and academic structure**. The
ACADIA APK is only the learning engine — it fetches everything here at runtime, so
you can add/change content **without rebuilding or republishing the app**.

## What lives here

| File | Purpose |
|------|---------|
| `structure.txt` | Canonical academic path (grades → streams → subjects → units → content types). Drives the app's navigation. |
| `manifest.json` | Content version. Bump `version` on every change so apps refresh. |
| `<path>/<subject>.json` | Per-subject index: the list of content items shown for each unit. |
| `<path>/<subject>/<detail>.json` | Detail files for quizzes/exams/flashcards (the actual questions/cards). |

## Folder layout for subject index files

```
high-school/grade_9/<subject>.json
high-school/grade_10/<subject>.json
high-school/grade_11/<stream>/<subject>.json      # stream = natural | social
high-school/grade_12/<stream>/<subject>.json
university/freshman/sem1/<stream>/<subject>.json   # stream = natural | social
university/freshman/sem2/<track>/<subject>.json    # track  = other_natural | pre_engineering
entrance/grade_<grade>/<subject>.json              # grade  = 9 | 10 | 11 | 12
```

`<subject>` is lowercase with spaces replaced by `_` (e.g. `Applied Mathematics` → `applied_mathematics`).

## Subject index schema (`<subject>.json`)

```json
{
  "subject": "Biology",
  "grade": "10",
  "units": [
    {
      "unit": "Unit 1: SUB-FIELDS OF BIOLOGY",
      "items": [
        {
          "id": "g10-bio-u1-video-1",
          "title": "Introduction to Biology",
          "content_type": "video",
          "download_url": "https://archive.org/download/.../intro.mp4",
          "file_format": "mp4",
          "free_content": true,
          "duration_seconds": 600,
          "file_size_mb": 25
        },
        {
          "id": "g10-bio-u1-note-1",
          "title": "Unit 1 Short Note",
          "content_type": "short_note",
          "download_url": "https://archive.org/download/.../unit1.pdf",
          "file_format": "pdf",
          "page_count": 12,
          "file_size_mb": 2
        },
        {
          "id": "g10-bio-u1-quiz-1",
          "title": "Unit 1 Quiz",
          "content_type": "quiz",
          "download_url": "https://raw.githubusercontent.com/nextgenethiopia-pro/content/main/high-school/grade_10/biology/unit1-quiz.json",
          "file_format": "json",
          "total_questions": 3
        }
      ]
    }
  ]
}
```

### `content_type` values
`video`, `short_note`, `quiz`, `exam`, `flashcard`, `past_paper`.

### Where files should be hosted (`download_url`)
- **video** → direct media file (mp4) on GitHub Releases / Internet Archive, or a hosted URL.
- **short_note / past_paper** → PDF on GitHub Releases / Internet Archive.
- **quiz / exam / flashcard** → a JSON detail file (see below), ideally in this repo.
- **images** (covers, banners) → ImgBB URL, referenced from Firestore.

> Keep large binaries (videos, big PDFs) in **GitHub Releases** or Internet Archive, not in the repo tree.

## Detail schemas

### Quiz / Exam / Past paper (`*-quiz.json`)
```json
{
  "title": "Unit 1 Quiz",
  "time_limit_minutes": 10,
  "questions": [
    {
      "question": "What is the study of living organisms called?",
      "options": ["Biology", "Chemistry", "Physics", "Geology"],
      "correct_answer": "Biology",
      "explanation": "Biology is the science of life."
    }
  ]
}
```

### Flashcards (`*-flashcards.json`)
```json
{
  "title": "Unit 1 Flashcards",
  "cards": [
    { "front": "Cell", "back": "The basic unit of life." }
  ]
}
```

## Entrance exam content

Entrance-exam prep is organised by **grade and subject** (independent of the
high-school/university tree). Use the **same subject-index schema** as above —
each entry in `units` is a *chapter*, and each item is a quiz/exam/past_paper:

```
entrance/grade_12/biology.json                 # index: chapters -> items
entrance/grade_12/biology/unit1-quiz.json      # quiz/exam detail (questions)
```

The app fetches `entrance/grade_<grade>/<subject>.json` based on the student's
selected grade and subject, groups items by chapter, and downloads each item's
`download_url` for offline use. `<subject>` follows the same lowercase/underscore
rule (e.g. `Aptitude` → `aptitude`). See `entrance/grade_12/biology.json` for a
worked example.

## Workflow to add/update content
1. Add or edit the subject index and detail files.
2. Bump `version` in `manifest.json`.
3. Commit & push. Apps pick up the change on next launch (structure/version check).

See `_TEMPLATE/` for copy-paste starting points.
