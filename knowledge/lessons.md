# Lessons

**2026-11-03 - base44 vite plugin auto-generates @/entities/ and @/functions/ imports.**
After removing the plugin, build fails because files like `@/entities/Subject` don't exist.
Fix: create `src/entities/EntityName.js` stubs that re-export from the compat layer.
Same for `src/functions/`.

**2026-12-02 - Vercel דוחה commits כשה-git email לא תואם לחשבון GitHub המחובר.**
Hobby plan לא תומך בשיתוף צוות. אם email ב-git config שונה מחשבון GitHub, deploy נחסם.
כלל: `git config user.email` חייב להיות אותו email כמו חשבון GitHub המחובר ל-Vercel.
תיקון: `git config user.email "hodaya.berckovitz@gmail.com"` + `git commit --amend --reset-author --no-edit` + force push.

**2026-12-02 - Supabase מייל אישור מפנה ל-localhost אם Site URL לא עודכן.**
ברירת מחדל Supabase: Site URL = localhost:3000. מייל האישור מוביל לשם ומכשיל.
כלל: אחרי כל deploy חדש, עדכן Authentication → URL Configuration → Site URL ל-domain האמיתי.

**2026-12-02 - base44 SDK כלל analytics ו-SendEmail — Supabase לא.**
אחרי מיגרציה, קריאות ל-base44.analytics.track() ו-base44.integrations.Core.SendEmail() קרסו.
כלל: כשמחליפים SDK, לסרוק את כל הקוד עם grep ולוודא שכל פונקציה שנקראת קיימת ב-wrapper החדש.
תיקון: הוסף stubs ריקים שמחזירים ערך ברירת מחדל במקום לקרוס.

**2026-11-03 - Never redirect to /Registration on a generic catch block.**
ChildSelector.jsx was doing `navigate('/Registration')` on any error in loadData —
including network errors after child registration. User saw a login loop.
Rule: only redirect to login on explicit 401/403. All other errors show UI feedback and let the user retry.
