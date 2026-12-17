# Outnet – פירוק APK לפרויקט Gradle

תהליך GitHub Actions שמקבל כתובת HTTPS של קובץ APK, מפרק אותו עם **JADX** ובונה ממנו פרויקט Gradle משוחזר להורדה – לבדיקת אפליקציות שבבעלותכם או שיש לכם הרשאה לבדוק.

## תוכן הריפו

| קובץ | תיאור |
|---|---|
| `outnet.apk` | קובץ APK לדוגמה / לבדיקה |
| `.github/workflows/jadx-to-gradle.yml` | ה-workflow **JADX APK to Gradle Project** |

## מה ה-workflow עושה

1. מאמת שהכתובת שהוזנה היא `https://` ומוריד את ה-APK (עד 500MB) ובודק שהוא ZIP תקין.
2. מתקין JADX 1.5.3 ומפרק את ה-APK (`jadx --show-bad-code`) – גם אם יש שגיאות חלקיות, ממשיך עם מה שנוצר.
3. בונה פרויקט Gradle שלד (`settings.gradle`, `build.gradle`, `app/build.gradle`) לפי החבילה מה-Manifest:
   - Android Gradle Plugin 8.7.3, `compileSdk 35`, `minSdk 21`, `targetSdk 28`
   - מעתיק את ה-sources, ה-resources, ה-Manifest וה-assets שפורקו
4. אורז את הפרויקט ל-ZIP (כולל `original.apk`, פלט JADX ולוג) ומעלה כ-Artifact בשם `jadx-gradle-project` (נשמר 7 ימים).

## הפעלה

`Actions → JADX APK to Gradle Project → Run workflow` עם:

- `apk_url` – כתובת HTTPS ישירה ל-APK (חובה)
- `project_name` – שם הפרויקט שייווצר (ברירת מחדל: `recovered-app`)

## מגבלות

- JADX מפרק bytecode – אינו משחזר קוד מקור או קבצי Gradle מקוריים.
- ייתכן שיהיה צורך בתיקונים ידניים ובספריות תלויות לפני שהפרויקט יתקמפל.
- ספריות native וחלק מהקוד המוגן/מעורבב לא משוחזרים.

> השתמשו רק באפליקציות שאתם הבעלים שלהן או שקיבלתם רשות לבדוק אותן.
