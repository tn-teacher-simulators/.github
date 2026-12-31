# ஆசிரியர் சிம்முலேட்டர் தளம் — TN Teacher Simulators

தமிழ்நாடு பள்ளிக் கல்வி ஆசிரியர்கள் உருவாக்கும் **ஊடாடும் (Interactive) கற்றல் சிம்முலேட்டர்களை** ஒரே இடத்தில் சேமித்து, நேரடியாக உலாவியில் இயக்கி, மதிப்பிட்டுப் பரிசு வழங்கும் திறந்த மூலத் திட்டம்.

ஒருங்கிணைப்பு: **P.MuthuKumar, GGHSS, Pochampalli, Krishnagiri**

## 📋 அனைத்துப் பாடங்களின் பட்டியல் — ஒரே இடத்தில்

👉 **[https://tn-teacher-simulators.github.io/](https://tn-teacher-simulators.github.io/)**

ஐந்து பாடங்களிலும் ஆசிரியர்கள் சமர்ப்பித்த **அனைத்துச் சிம்முலேட்டர்களும் ஒரே பட்டியலில்** — **பாடத் தலைப்பு · ஆசிரியர் பெயர் · சிம்முலேசன் இணைப்பு · மதிப்பெண்** (ஆசிரியர் மதிப்பீட்டு சராசரி, தரவரிசை, பரிசு). தேடல் / பாடம் / ஆசிரியர் வடிகட்டி மற்றும் வரிசைப்படுத்தல் உண்டு.

ஒவ்வொரு பாட gallery-யிலும் **🃏 அட்டைகள் ⇄ 📋 பட்டியல்** மாற்றி உள்ளது — அந்தப் பாடத்தின் அனைத்து ஆசிரியர்கள், சிம்முலேட்டர்கள், மதிப்பெண்களை அட்டவணையாகப் பார்க்கலாம். பட்டியலிலிருந்தே **⭐ மதிப்பிடு** / **▶ இயக்கு** / **🎓 சான்றிதழ்** இணைப்புகள் வேலை செய்யும்.

## 📚 தலைப்புகள் (Repositories)

| தலைப்பு | Gallery (Live) | Repository |
|---|---|---|
| பொருள் நோக்கு நிரலாக்கம் (OOPs) | [oops gallery](https://tn-teacher-simulators.github.io/oops/) | [oops](https://github.com/tn-teacher-simulators/oops) |
| தரவுத்தளம் (Database) | [database gallery](https://tn-teacher-simulators.github.io/database/) | [database](https://github.com/tn-teacher-simulators/database) |
| SQL — Lesson 12 | [sql-lesson-12 gallery](https://tn-teacher-simulators.github.io/sql-lesson-12/) | [sql-lesson-12](https://github.com/tn-teacher-simulators/sql-lesson-12) |
| Python with CSV | [python-with-csv gallery](https://tn-teacher-simulators.github.io/python-with-csv/) | [python-with-csv](https://github.com/tn-teacher-simulators/python-with-csv) |
| Python with C++ | [python-with-cpp gallery](https://tn-teacher-simulators.github.io/python-with-cpp/) | [python-with-cpp](https://github.com/tn-teacher-simulators/python-with-cpp) |

## 🚀 ஆசிரியர்கள் எப்படிச் சமர்ப்பிப்பது?

1. உங்கள் தலைப்பின் repository-ஐ **Fork** செய்யவும்.
2. `submissions/<topic>/<ஆசிரியர்-பெயர்>-<தலைப்பு>/` folder உருவாக்கி `index.html` + `info.json` சேர்க்கவும் (மாதிரி: `info.sample.json`). `info.json`-ல் உங்கள் GitHub பயனர் பெயரை (`github_username`) கட்டாயம் நிரப்பவும்.
3. **Pull Request** அனுப்பவும் — GitHub Actions தானாகச் சரிபார்க்கும் (validate).
4. Merge ஆனதும் `Deploy gallery to Pages` workflow gallery card-ஐ, சிம்முலேட்டர் பக்கத்தை ~1–2 நிமிடத்தில் தானாக வெளியிடும்.
5. **ஒரே ஆசிரியர் ஒரே பாடத்தில் எத்தனை சிம்முலேட்டர்கள் வேண்டுமானாலும்** தனித்தனி folder-களாகச் சமர்ப்பிக்கலாம் — ஒவ்வொன்றும் தனி card, தனி மதிப்பீடு. ஆனால் பரிசுக்கு அந்த ஆசிரியரின் **சிறந்த சிம்முலேட்டர் மட்டுமே** எடுத்துக்கொள்ளப்படும்.

- விதிகள்: ஒவ்வொரு repo-வின் `CONTRIBUTING.md`
- **Offline Ready:** வெளிப்புற CDN / Google Fonts / API கூடாது.
- `index.html` ≤ 5 MB · folder ≤ 15 MB · single file ≤ 8 MB.
- உரிமம்: code **MIT**, ஆசிரியர் படைப்புகள் **CC BY-SA 4.0**.

## 🏆 ஆசிரியர் மதிப்பீடு & பரிசு (Peer Review)

100 மதிப்பெண்கள்: **கல்வித் தெளிவு 30 · இயங்குதன்மை 25 · வடிவமைப்பு & மொழி 20 · புதுமை 15 · இணையச் சார்பின்மை 10**.

- **மற்ற ஆசிரியர்களே** ஒவ்வொரு சிம்முலேட்டரையும் இயக்கிப் பார்த்து, gallery card-ல் உள்ள **⭐ மதிப்பிடு** பொத்தானைப் பயன்படுத்தி 1–5 மதிப்பெண் (100-க்கு மாற்றம்) கொடுப்பார்கள்.
- மதிப்பீடு GitHub Issue ஆகப் பதிவாகும்; GitHub Actions தானாகச் சரிபார்த்து, சராசரி மதிப்பெண், தரவரிசை, பரிசு வெற்றியாளர்களை 1–2 நிமிடத்தில் gallery-யில் புதுப்பிக்கும்.
- **தகுதி:** அந்தப் பாடத்தில் சிம்முலேட்டரைச் சமர்ப்பித்து merge ஆன ஆசிரியர் மட்டுமே மற்றவர்களை மதிப்பிடலாம்; சொந்த சிம்முலேட்டரை மதிப்பிட முடியாது.
- **பரிசு:** ஒவ்வொரு தலைப்பிலும் முதலிடம் 🥇, இரண்டாமிடம் 🥈, மூன்றாமிடம் 🥉 (வேறுபட்ட ஆசிரியர்கள்; ஒரு ஆசிரியரின் சிறந்த சிம்முலேட்டர் மட்டும்). வெற்றியாளர்களுக்குப் **பரிசுச் சான்றிதழ்**, அனைத்துச் சமர்ப்பிப்புகளுக்கும் **பங்கேற்புச் சான்றிதழ்** — gallery-யிலிருந்து நேரடியாக அச்சிடலாம் / PDF ஆகச் சேமிக்கலாம்.
- தரவரிசை: ஒவ்வொரு gallery-யின் **🏆 மதிப்பீடு & பரிசு** tab (`ratings.json` → `leaderboard.json`).
- **Deadline & பரிசு விவரம்:** `prizes.json` / Repository Announcement-ல் அறிவிக்கப்படும். Deadline-க்கு முன் merge ஆன PR மட்டுமே தகுதி.
- முழு விதிகள்: ஒவ்வொரு repo-வின் `EVALUATION.md`.

## 🧪 இப்போது உள்ள மாதிரி சிம்முலேட்டர்கள்

- அனைத்தும் ஒரே பட்டியலில்: [ஆசிரியர் சிம்முலேட்டர்கள் — அனைத்துப் பாடங்களின் பட்டியல்](https://tn-teacher-simulators.github.io/)
- OOPs: [Class & Object](https://tn-teacher-simulators.github.io/oops/submissions/oops/muthukumar-class-object/)
- Database: [Database Types](https://tn-teacher-simulators.github.io/database/submissions/database/muthukumar-database/)
- SQL: [SQL Lesson 12](https://tn-teacher-simulators.github.io/sql-lesson-12/submissions/sql-lesson-12/muthukumar-sql-lesson12/)
- Python with CSV: [CSV File Handling](https://tn-teacher-simulators.github.io/python-with-csv/submissions/python-with-csv/muthukumar-python-csv/)
- Python with C++: [Python vs C++ ஒப்பீடு](https://tn-teacher-simulators.github.io/python-with-cpp/submissions/python-with-cpp/muthukumar-python-cpp/)

---

உருவாக்கியவர்: P.MuthuKumar, GGHSS, Pochampalli, Krishnagiri · Open Source Teacher Simulators
