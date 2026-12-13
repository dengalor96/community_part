# Multi-Exam Platform / منصة الامتحانات المتعددة

Static PWA (HTML/CSS/vanilla JS) for GitHub Pages. One engine, unlimited exams as JSON files in `data/exams/`.

## Publish / النشر
GitHub → Settings → Pages → **Deploy from a branch** → Branch `main`, folder `/ (root)` → Save. Site: `https://<user>.github.io/<repo>/`.
Upload the folders themselves (css, js, data, assets), not the files inside them.

## Add an exam / إضافة اختبار
1. Open `exam-builder.html` (link in the site footer), fill the form, press **Preview**, then **Download**.
2. Two files download: `<id>.json` and `exams-index.json`.
3. On GitHub: upload `<id>.json` into `data/exams/` and `exams-index.json` into `data/` (replace the old one). Commit. Live in ~1 minute.

1. افتح `exam-builder.html` (رابطه في أسفل الموقع)، املأ النموذج، اضغط **معاينة** ثم **تحميل**.
2. ينزل ملفان: `<id>.json` و`exams-index.json`.
3. على GitHub ارفع `<id>.json` إلى `data/exams/` و`exams-index.json` إلى `data/` (يستبدل القديم) ثم Commit.

Edit: open the exam in the builder (*Open exam file*), change, download, upload with the same name. Remove: delete the file and its line in `exams-index.json`, or set `"status": "inactive"`.
Manual: add `{ "id": "my-exam", "file": "my-exam.json" }` to `data/exams-index.json`.

## Exam format
`id`, `title{ar,en}`, `description{ar,en}`, `category{ar,en}`, `icon`, `duration`, `passingScore`, `status`, `languages`, `settings` (`timer`, `shuffleQuestions`, `shuffleAnswers`, `allowBack`, `showCorrectAnswers`), `questions[]` with types `multiple-choice`, `multiple-select`, `true-false`, `short-answer`.

If the app code changes, bump `CACHE_NAME` in `service-worker.js`.
