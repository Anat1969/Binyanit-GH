# התחדשות בניינית אשדוד – תכנית 603-0972307

אתר ציבורי בעברית (RTL) לבדיקת פוטנציאל תכנוני ראשוני לפי תכנית ההתחדשות הבניינית של אשדוד.
Next.js 15 (App Router) + Supabase (פרויקט ASHDODMAP, cbhexpybdggwzyakgagd) + Vercel.
בעלות ולוגו: עיריית אשדוד. אפליקציה ציבורית, בלי כניסה והרשאות, לשימוש אינפורמטיבי בלבד (ענת, 26.11.2026). מחוברת רק לאפליקציית ההתחדשות העירונית.
- 26.11.2026: כל הנתונים והפונקציות עברו מ-cultura-GH ל-ASHDODMAP, כי זו אפליקציה לצרכים עירוניים (בקשת ענת). העתקה עם אותם מזהים, ובדיקת binyanit_lookup זהה בשני הפרויקטים. PostGIS ב-ASHDODMAP יושב בסכמה public.

## כללי עבודה קבועים (מתיקונים של ענת)
- לכל אפליקציה: אייקון אפליקציה מעוצב (app/icon.svg, app/apple-icon.png, public/icon-192.png, public/icon-512.png, app/manifest.ts). האייקון כאן: חתך בניין, קומות קיימות באפור, קומות נוספות בלבן וקומת גג חלקית. ה"ללא אייקונים" חל על הממשק, לא על אייקון האפליקציה.
- בלי תלות במפתח API בתשלום. תוכן הסבר ותשובות נכתב מראש (src/content/plan-story.ts, src/content/faq.ts) עם הפניה לסעיפים, כמו באתר "מה נבנה סביבי". ANTHROPIC_API_KEY הוא תוספת אופציונלית בלבד.
- AI לניסוח תשובות: ענת ביקשה במפורש API חינמי. סדר: ANTHROPIC_API_KEY, אחר כך GEMINI_API_KEY (חינמי עם מפתח), אחרת Pollinations בלי מפתח (private). כל תשובה עוברת groundedAnswer: כל מספר חייב להופיע בקטעים, וחייבת הפניה לסעיף. אחרת מוצגים הקטעים עצמם. FREE_LLM_DISABLED=1 מכבה.
- דף המסמכים פתוח לעריכה לכולם, בלי קוד (החלטה של ענת, 11.10.2026: "פשוט תאפשר לעלות עוד מסמכים"). הוספה (כמה קבצים יחד), שינוי שם, סיווג ותיאור, והסרה רכה. API: /api/docs (POST/DELETE) ו-/api/docs/upload (Vercel Blob, store binyanit-docs, עד 100MB). פונקציות: binyanit_doc_save, binyanit_doc_archive (security definer, anon). מחיקה רכה בלבד (archived).
  - 18.11.2026 (שער אבטחה): `/api/docs` קורא לפונקציות דרך `serverSupabase()` (`src/lib/supabase.ts`), שמשתמש ב-`SUPABASE_SERVICE_ROLE_KEY` כשהוא מוגדר ב-Vercel. אחרי שהמפתח נוסף, חוסמים את binyanit_doc_save ו-binyanit_doc_archive ל-anon. העריכה בממשק נשארת פתוחה לכולם, ורק הקריאה הישירה למסד, שעוקפת את הבדיקות של ה-route, נחסמת.
- מסמכי התכנית הרשמיים יושבים ב-public/docs בשמות אנגליים; השם בעברית נשמר בטבלה binyanit_plan_documents.
- קוד עריכה (hash ב-binyanit_admin_secret) נשאר רק לייבוא שכבות ולטעינת נוסח ההוראות (/api/admin/*).
- שכבות התשריט: ייבוא ממינהל התכנון (Xplan, ags.iplan.gov.il) דרך POST /api/admin/import-xplan (עם קוד). "הנחיות מיוחדות" בתשריט אינן מבחינות בין הקצאה לציבור להנחיות ב׳, ולכן בתוך הפוליגון הבחירה ידנית. "גבול מגבלות בניה" משמש כרדיוס מגן קידוח (הסקה, לאמת).
- הוראות התכנית מילה במילה: טבלה binyanit_plan_text, נטענת ב-POST /api/admin/plan-text אחרי המרת ה-PDF ובדיקה ידנית. מוצגת עם חיפוש בדף הוראות התכנית (/provisions).
- מבא"ת חוסם גישה אוטומטית למסמכים. לא לעקוף; המסמכים מגיעים מהעלאה של ענת.

## מערכת עיצוב וזרימה (סקירה 11.10.2026, docs/TASKS-2026-10-11.md)
- שמות הדפים במקור אחד: `src/content/site.ts` (PAGE, GROUPS, FLOW). התפריט, הכותרות, רצועת "הקודם / הבא" ומפת האתר בדף הבית נבנים ממנו, וכל כפתור שמפנה לדף משתמש ב-PAGE.x.label. דף חדש = שורה ב-site.ts.
- סדר הזרימה: ראשי · התכנית (בקצרה, הוראות, שאלות) · הבניין שלי (בדיקת כתובת) · מפות (תשריט, תנועה) · רובעים (צורכי ציבור, מכסות) · מקורות (מסמכים). "שאלות על התכנית" אחרי ההוראות, לבקשת ענת.
- כל דף פנימי פותח ב-`PageHead` (מיקום באתר, תווית, כותרת page-title, הסבר, תוספות). PageFlow בתחתית כל דף מה-layout.
- טקסט הסבר עובר דרך `Prose`: משפט = פסקה עם מרווח, פסיק = שורה חדשה (בקשת ענת). לא על נוסח מחייב ולא על טבלאות.
- פונט אחד: IBM Plex Sans Hebrew, גם למספרים (.num = tabular-nums). Heebo הוסר. מונו רק בתוויות בתוך מפות SVG.
- סולם: --fs-num 12, --fs-xs 13 (מינימום לעברית), --fs-s 14, --fs-m 16, --fs-l 20. עובי לפי תפקיד: display/page-title 300, h2 400, h3 500, label 500.
- ניגודיות הוגברה בטוקנים (ink-2, muted, line, line-strong) גם במצב כהה. כפתור בחירה קטן אחד לכל האתר: .tchip.
- לוגו עיריית אשדוד: public/brand/ashdod-logo.png (רקע שקוף) ליד שם האפליקציה; פס בצבעי הלוגו בראש הכותרת.
- חיפוש בתוך התכנית נמצא בדף ההוראות (/provisions). דף השאלות לא מציג את הנוסח המלא (PlanText הוסר).
- מפת בדיקת הכתובת טוענת את תוסף ה-RTL (public/vendor/mapbox-gl-rtl-text.js) כמו מפת הרובעים, אחרת שמות הרחובות הפוכים.
- מלכודת סביבה: node_modules מקומי יכול להישאר עם גרסה אחרת של pdfjs-dist מענף אחר (5.x במקום 4.10.38), ואז קריאת PDF בבדיקת הכתובת נכשלת מקומית בלבד. לפני בדיקות: `npm install`.
- בדיקות Playwright במחשב של ענת: הדפדפן המותקן הוא headless shell 1243; להריץ עם PW_EXE=<נתיב chrome-headless-shell.exe>. לא להריץ next build בזמן ששרת הבדיקה רץ.

## עיקרון־על
- כל מספר מחושב רק ב-`src/engine` (מנוע כללים דטרמיניסטי עם בדיקות). ה-LLM רק מסביר ועונה מתוך הוראות התכנית, עם סעיפים.
- כל תוצאה מסומנת: פוטנציאל תכנוני ראשוני, לא זכויות מוקנות, כפוף לשיקול דעת הוועדה (7.2.1, 6.1.3).
- פרמטרים מספריים של התכנית: רק ב-`src/engine/config.ts`. שינוי כלל = שינוי config + בדיקה ב-`engine.test.ts`.

## מבנה
- `src/engine` – מנוע הכללים ובדיקות (טבלה 5, 4.1.2, הקצאה לציבור, חריגים, מכסות רובעים).
- `src/content/plan-story.ts` – דף התכנית במילים פשוטות (/plan/603-0972307), בפורמט של ashdod-ma-nivne: פרקים, עובדות עם רמת ודאות, מקורות.
- `src/content/faq.ts` – מאגר תשובות מוכנות לשאלות נפוצות. הסוכן מחפש בו לפני הצגת סעיפים.
- `src/content/plan-sections.ts` – קורפוס הסוכן. כרגע נוסח עבודה מתוך תקציר הכללים; להחליף בנוסח המאושר.
- `src/content/plan-meta.ts` – פרטי התכנית לפי Xplan: פרסום ברשומות 31.5.2026, תוקף עד 31.5.2031. קוד כמות 120 פורש כיח"ד (22,565 מאושרות, 13,627 תוספת).
- `app/api/*` – geocode (Nominatim), lookup (PostGIS RPC), layers, qa, explain, checks, quarters, status.
- `scripts/import-kml.mjs` – המרת KML/GeoJSON מהתשריט ל-SQL עבור `binyanit_layers`.

## בדיקת כתובת (/check)
- מפת רקע: OpenFreeMap positron (חינמי, בלי מפתח), נפילה לאריחי OSM. תצלום אוויר: Esri World Imagery. CARTO דורש עכשיו מפתח, לא להשתמש.
- רובע תמיד משויך: מהתשריט, אחרת מ-OSM (suburb בתוצאת Nominatim), אחרת פוליגון ב-rovaim.geojson או הקרוב ביותר (src/lib/quarter.ts). אין "רובע לא ידוע".
- טעון חיזוק אינו בחירה: נגזר משנת ההיתר (לפני 1.1.1980, כמו תמ"א 38, לאימות מול ההגדרות). RETROFIT_PERMIT_BEFORE_YEAR ב-config.
- מילוי אוטומטי: PDF נקרא בדפדפן (pdfjs-dist, worker ב-public/pdf.worker.min.mjs, גרסה נעוצה), חילוץ דטרמיניסטי ב-src/lib/extract.ts עם ציטוט. מסמך סרוק: הזנה ידנית.
- 3 דוגמאות מסומנות כדוגמה במסך וב-PDF.
- PDF: שבירת עמודים רק בין בלוקים (h3/p/tr/li/.pdf-block), שוליים 10 מ"מ. רשימות עם סמן כתוב, לא list-style (html2canvas שובר אותו ב-RTL).
## עמוד הוראות התכנית (/provisions, כפתור "הוראות התכנית")
- שבעה פרקים לפי מבנה הוראות תכנית במבא"ת. אקורדיון: פרק אחד וסעיף אחד פתוחים בכל רגע.
- מקור: `src/content/plan-provisions.ts`. פרק 1 מ-plan-meta (Xplan). סעיפים מילה במילה מ-binyanit_plan_text לפי מספר סעיף; כשאין נוסח מאושר בפרק מוצג נוסח העבודה מ-plan-sections.ts עם תווית "נוסח עבודה".
- בתפריט: "התכנית בקצרה" (/plan) ו"הוראות התכנית" (/provisions), עם חיפוש בתוך התכנית בראש הדף.

## עמוד צורכי ציבור (/program, /program/[id])
- מקור אמת: `src/data/program.json` (נספח הפרוגרמה, 30.6.2025). כל מספר במסך ממופה לשדה; אין חישובים מלבד חיפוש ערכי קבוצה (י'+י"א+י"ג). אפיון: `docs/PROGRAM_SPEC.md`.
- PDF: `public/docs/program-appendix.pdf`, קישורי מקור `#page=N` (עמ' 3 מתודולוגיה, 4 קיבולת, 5 כיתות לא מנוצלות, 6-13 רובעים, 14 חינוך, 15 קהילה, 16 כושר נשיאה).
- פוליגונים: `public/data/rovaim.geojson`, משוערים (approximate:true): וורונוי מנקודות רובע ב-OSM, חתוך לגבול התכנית הרשמי. מע"ר צפון: נקודה משוערת. להחליף בשכבת GIS עירונית.
- מפת רקע OpenFreeMap (positron), עם נפילה לרקע ריק אם לא נטענה. תוסף RTL מקומי (public/vendor/mapbox-gl-rtl-text.js), בלעדיו התוויות בעברית הפוכות.
- תלת מימד רק במצב "תוספת יח"ד": נפח אפור (5 גוונים) לפי added_max_5y × 0.5 מ', עולה מגבול רובע מקווקו. שאר המצבים שטוחים (פיצ' 0). גירעון אינו גובה: מוצג בצבע ובתווית מתחת לשם. קו אדום מקווקו = "ללא כושר נשיאה" לפי מקרא עמ' 16.
- שמות הרובעים: סמני HTML במרכז הפוליגון (עובדים גם בלי רקע). מקרא על המפה במסך רחב, מתחתיה בנייד.
- צבע שמור לרמזור (כושר נשיאה) ולמפת חום (חרדים). כל השאר בגווני אפור מול שחור ולבן. טבלאות הנושאים בלשוניות, כפתורי הרובעים מעל המפה.
- "שנת הקמה": ב-JSON יש מקרא בלבד, בלי שיוך לרובע, ולכן מוצג מצב "אין נתון".
- טבלאות: TanStack, מיון בכל עמודה (לחיצה ראשונה תמיד עולה), ריקים בסוף. מצב כהה: טוקנים ב-:root עם prefers-color-scheme.

## עמוד רחובות ותנועה (/traffic)
- מקור: נספח תנועה וקישוריות, קראוס-חן, 10.7.2025, 1:5000, חתום לאישור. השכבות חולצו מה-PDF הווקטורי לפי צבעי המקרא (`scripts/traffic/extract.py`), ופוצלו לקבצים סטטיים ב-`public/data/traffic` (`node scripts/traffic/split.mjs <out>`). הרקע הקדסטרי בקובץ נפרד, נטען אחרי השכבות.
- קואורדינטות גיליון בלבד (1 יחידה = 1.764 מ'), לא EPSG:2039. לכן אין שילוב עם בדיקת כתובת; העמוד מקושר מבורר סיווג הרחוב הידני ב-/check.
- שמות השכבות בשפת האתר (STREET_CLASS_LABEL), עם נוסח הגיליון כשהוא שונה: `src/content/traffic.ts`. "רחוב פעיל" = רחוב עם חזית פעילה; "ציר מתע"ן" = ציר הסעת המונים.
- שטחים באפור: אין להם פריט במקרא, ולא מפרשים אותם. הקשר בין "אזורים לאיתור מתחמים להתחדשות עירונית" להנחיות מיוחדות ב׳ בתשריט הוא הערכה, לאמת.
- מעמד הנספח (מנחה או מחייב) לא אומת מול ההוראות.
- אפיון ותכנית עבודה (ייחוס גאוגרפי, טעינה ל-street_class, שאלות פתוחות, פרומפט): `docs/TRAFFIC_SPEC.md`. מצב לכל שכבה (קיים/מוצע/מנחה/לבירור) לפי האפיון של ענת.
## מפת התשריט (/sheet)
- נספח העזר הגרפי לתשריט כ-SVG בשכבות, בקואורדינטות הגיליון (לא מעוגן גאוגרפית). נתונים: `public/data/sheet-layers.json`, רקעים: `public/sheet/`. הפקה מה-PDF: `scripts/sheet/`.
- שכבות: חזית פעילה, ציר מתע"ן, חיבורי תנועה, הפרשות לצורכי ציבור, תחום לאיתור מתחמים להתחדשות (31 תחומים עם אזור לחיצה), גבול התכנית.
- בדיקת נקודה: קו נחשב חל עד 22 יחידות גיליון (כ-60 מ' ב-1:7,500) – הנחה גרפית, לא כלל תכנית.
- טבלת הקומות בעמוד נלקחת מ-config.ts. מחלקת השורש `tashrit` (המחלקה `sheet` תפוסה בדוח ה-PDF).
- שלב 2: עיגון הגיליון לקואורדינטות כדי לחבר את בדיקת הכתובת לשכבות.

## Supabase
- כל הטבלאות בקידומת `binyanit_` (פרויקט משותף). RLS פעיל: קריאה ציבורית למסמכים, שכבות ומכסות; הוספה אנונימית בלבד ל-address_checks ו-qa_logs; אין כתיבה אחרת דרך anon.
- פונקציות: `binyanit_lookup(lon, lat)`, `binyanit_layer_geojson(kind)`.
- מלכודת: כלי ה-SQL של Supabase MCP נתקע על שאילתות מרובות שורות. לשלוח כל פקודה בשורה אחת.
- הסביבה בענן לא מגיעה ל-supabase.co; נתונים דרך כלי ה-SQL.

## הנחות פרשנות במנוע (לאימות מול ההוראות)
- "35 מ"ר ליח"ד" בקומה המורחבת מחושב לפי יח"ד בקומה טיפוסית (יח"ד ÷ קומות).
- מבנה קטן: שטח קומה × מספר קומות ≤ 400 מ"ר.
- תכסית 60% ברחוב כלל עירוני, 70% ברחוב פעיל / ציר הסעת המונים.
- גובה משוער: 3.3 מ' לקומה (תצוגה בלבד).

## פריסה
- Vercel: פרויקט binyanit-ashdod (prj_LQx5xXAWXKLTDlzCD1JHMqbdFl0S), אזור icn1 (ליד Supabase בסיאול). כתובת: https://binyanit-ashdod.vercel.app
- מלכודת: כמה סשנים עובדים במקביל על ענפים שונים, וכל פריסה לייצור מחליפה את הקודמת. לפני create_deployment: list_deployments לפרויקט, ואם הפריסה האחרונה מענף אחר, למזג את הענף שלה (git merge, לא rebase) ורק אז לפרוס. אחרת עבודה של סשן אחר נעלמת מהאתר.
- קישור Git לפרויקט נכשל ב-500 מה-API, ולכן אין פריסה אוטומטית בדחיפה. פריסה: create_deployment עם gitSource {org: Anat1969, repo: Binyanit-GH, ref: הענף}.
- אימות חי: Vercel sandbox עם curl (הסביבה בענן לא מגיעה ל-vercel.app).

## בדיקות
- `npm test` – vitest (מנוע, אחזור, סיכום).
- `npx next build && npx playwright test` – כל הכפתורים, דסקטופ ונייד, עם מוקים ל-API.

## שלב 2
- משיכה אוטומטית של נתוני בניין.
- שכבת רובעים אמיתית (ב-ASHDODMAP הרובעים סכמטיים, לא לשימוש).

## Lessons from the round of 11-12.10.2026 (the client: "excellent")
- What worked: merging all the branches before every review; a table of tasks→status (docs/TASKS-2026-10-11.md); fixes at the system level (tokens, site.ts, PageHead, PageFlow, Prose) instead of page by page; full-page screenshots via a Playwright script at 1280 and 390; comparison with the live site when a feature fails locally.
- What didn't work: 7 branches in parallel without integration; screenshots in the in-app browser (stuck); next build while the test server was running; a stale node_modules.
- Open: React error 418 (render mismatch) on the quarter pages in the built version only, when switching between quarters quickly. Existed before the review, the page displays fine. Two Playwright tests fail on and off because of it.
- Next upgrade (from the app-dna ledger): anchoring the sheet and the traffic appendix to coordinates and connecting them to the address check; a link that shares a calculation result; a presentation mode for the committee meeting.
- The general method has moved to the skill `app-dna` (~/.claude/skills/app-dna). The integration branch: claude/integrate-all.
