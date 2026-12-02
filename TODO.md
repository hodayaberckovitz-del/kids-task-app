# TODO — kids-task-app

## דחוף
- [ ] **Supabase Site URL** → Authentication → URL Configuration → `https://kids-task-app-sable.vercel.app` + הוסף Redirect URL
- [ ] בדיקת הרשמה end-to-end: הרשמה → אישור מייל → כניסה → Dashboard
- [ ] צור bucket `app-uploads` ב-Supabase Storage (להעלאת תמונות)

## חנות Google Play
- [ ] הוסף Capacitor לפרויקט
- [ ] בנה APK/AAB
- [ ] העלה ל-Google Play Console

## webtop
- [ ] המר את פונקציית syncWebtopHomework ל-Supabase Edge Function (כרגע Deno מbase44)

## תקלות שנמצאו (טעונות תיקון)
- [ ] reward.token_cost לא בסכמה — שדה הוא `cost`, פרסים תמיד בחינם
- [ ] bonus_activities: שדות חסרים בסכמה (bonus_tokens, unlock_condition, icon, expires_at)
- [ ] ChildSelector לא בזרימה — אחרי כניסה אין בחירת ילד פעילה
