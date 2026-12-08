HISTOSPOT | VETERINARY PRACTICAL SERIES
=======================================
Student-built, independent histology study and practical-training app. Version 1.4 adds cleaned microscope fields, expanded Label prompts, duplicate-aware fixed forms, session recovery, history backup, a 19-image reference-only archive, and optional PWA support when hosted over HTTPS.
This is not an official application of Cairo University or the Faculty.

RUN THE APP
-----------
1. Download Histology_Practical_App.zip.
2. Extract the ZIP archive into a normal folder.
3. Open index.html in Chrome or Microsoft Edge.
4. No internet connection or installation is required.

DEPARTMENT-STYLE PRACTICAL FORMAT
--------------------------------
Every mock exam (Random + Forms A-E) is constrained to the final format:
- Exactly 20 image stations.
- Exactly 10 Microscope specimens.
- Exactly 10 Monitor specimens.
- Exactly 3 Label questions, each on a different Monitor station.
- The other 7 Monitor stations ask for specimen identification only.
- Each of the 3 Label stations contains one selected Label prompt.

The app checks this specification before launching a mock exam: exactly 20 unique station IDs, 10 Microscope + 10 Monitor and exactly 3 Label prompts on 3 distinct Monitor images. If the check fails, the mock will not start.

COVERAGE PLAN
-------------
- Random: 10 Microscope specimens selected from the complete Microscope bank + all 10 Monitor specimens.
- Forms A-D and E: 10 Microscope stations each, distributed in a round-robin plan so exact duplicate source images are not paired in the same form.
- The five fixed forms together cover all 49 named Microscope entries, with one planned review repeat in Form E.
- The five duplicate image pairs found in the source are separated across fixed forms; the random model also avoids selecting both members of a known duplicate pair.
- All 10 Monitor images appear in every mock form; 3 of them receive a random Label task each time.

STUDY TOOLS (NOT DEPARTMENT-STYLE MOCK EXAMS)
---------------------------------------------
- Full specimen review: all 59 indexed images.
- Label Lab: all 49 Label prompts transcribed from the annotated Monitor pages.
- Topic review: focused practice by tissue group.
These study tools are intentionally separate from the 20-station mock exam so they do not misrepresent the exam format.

SMART GRADING
-------------
- Accepts exact names and curated aliases.
- Normalizes capitalization, punctuation, common abbreviations, grey/gray, fibre/fiber, disk/disc, and related variants.
- Accepts small spelling mistakes and transposed letters when the intended term is clear.
- Supports common Arabic equivalents; Arabic diacritics and common letter variants are normalized.
- Borderline answers are marked Needs Review instead of being rejected automatically. They can be manually accepted or rejected in the results screen.
- Clear incorrect and blank answers remain separate from borderline answers.
- Label performance is shown separately; official grade weighting for the Label questions was not specified.

TIME & RESULTS
--------------
- The timer defaults to 25 seconds per station and can be adjusted or disabled. This is a practice default, not a confirmed official station time.
- Results, progress, and coverage are stored locally in the browser on this device. An unfinished session is auto-saved and can be resumed after refresh. History can be exported and imported as a JSON backup. When hosted over HTTPS, the project also includes a PWA manifest and service worker for installability and offline caching.
- Single-attempt results can be exported as CSV; the complete history can be backed up/restored as JSON.
- No login, server, account, or internet connection is required for the standalone study app. Results are stored locally in the same browser/device; export a JSON backup before clearing browser data or moving to another device. The standalone HTML and extracted ZIP should be treated as separate storage locations.

SOURCE SCOPE
------------
The graded bank contains 49 titled Microscope specimen entries and 10 Monitor specimens (59 indexed entries), plus 49 Label prompts transcribed from the annotated pages (PDF pages 2, 8, 20, 32, 41, 47, 50, 53, 59, and 62). Four additional prompts were added after checking the visible tendon and skeletal-muscle annotations. The Label Lab presents prompts as text beside the clean Monitor image; it does not draw arrows on the image because the source annotation positions are not geometrically mapped to the clean specimen images. Several specimen entries reuse exactly the same image in the source PDF; the app keeps the original labels but separates these duplicate visuals across mock forms where possible.
Pages 128-146 contain 19 embedded image-only panels with no specimen titles or labels in the PDF text. Version 1.4 includes them in a separate reference-only gallery, outside graded exams and answer keys; the 19 pages are kept viewable by their original PDF page number, with no invented sample names. Confirm with course staff whether and how these pages are examinable before adding labels or grading keys.

BRAND / FUTURE EXPANSION
------------------------
HistoSpot is the first module in a reusable Veterinary Practical Series visual identity. The brand metadata reads STUDENT PROJECT · CAIRO and the interface states that it is not officially affiliated with the Faculty or University. The interface, sample data, and exam logic are separated into different files, which gives future subject modules a reusable starting point. A multi-subject platform with accounts, synchronized progress, teacher controls, and shared cohorts would still require a backend and a more formal module/configuration layer.


QUALITY REVIEW · VERSION 1.4
-----------------------------
- Removed visible specimen titles/annotation overlays from selected microscope images where a clean source panel was available.
- Separated the five exact-duplicate image pairs in fixed Forms A-E; random mocks also avoid selecting both members of a pair.
- Fixed Form E review repetition to use a unique station ID while preserving sample coverage tracking.
- Added two omitted tendon Labels and two omitted skeletal-muscle Labels (49 Label tasks total).
- Added resume support and JSON history backup/restore, plus optional PWA support for HTTPS hosting.
- Tested the six 20-station mock forms, 10+10 split, exactly 3 Labels on distinct Monitor images, full 49-item microscope coverage, grading examples, standalone image loading, and desktop/mobile layout.
- Added 19 unnamed source images (PDF pages 128-146) to a reference-only gallery, not to graded exams.
- Changed the brand meta line to STUDENT PROJECT · CAIRO to avoid implying official faculty or university affiliation.
- Timer duration remains configurable; 25 seconds is not confirmed as official.
