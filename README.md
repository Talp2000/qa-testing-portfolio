# 🏦 ParaBank QA Testing Project — STD & Test Cases

![Testing Type](https://img.shields.io/badge/Testing-Manual%20QA-blue)
![System Under Test](https://img.shields.io/badge/SUT-ParaBank%20Demo-green)
![Document](https://img.shields.io/badge/Doc-STD%20v1.0-orange)

פרויקט בדיקות תוכנה ידניות (Manual QA) עבור מערכת הבנקאות המקוונת **ParaBank** מבית Parasoft.  
המאגר (Repository) מכיל מסמך אפיון בדיקות תוכנה (**STD - Software Test Description**) ותסריטי בדיקה מפורטים (**Test Cases**) המכסים את התהליכים העסקיים המרכזיים במערכת.

---

## 📋 תוכן עניינים
1. [פרטי מסמך (Document Control)](#1-פרטי-מסמך-document-control)
2. [מטרת המסמך והיקף הבדיקות (Scope)](#2-מטרת-המסמך-והיקף-הבדיקות-scope)
3. [סביבת בדיקות והגדרות מקדימות (Test Environment)](#3-סביבת-בדיקות-והגדרות-מקדימות-test-environment)
4. [תרחישי בדיקה (Test Cases)](#4-תרחישי-בדיקה-test-cases)
5. [הנחיות להרצת הבדיקות](#5-הנחיות-להרצת-הבדיקות)

---

## 1. פרטי מסמך (Document Control)

| שדה | פירוט |
| :--- | :--- |
| **מזהה מסמך** | `STD-ParaBank-v1.0` |
| **מערכת נבדקת (SUT)** | ParaBank Online Banking (`parabank.parasoft.com/parabank`) |
| **גרסת מסמך** | 1.0 |
| **סוג בדיקות** | בדיקות פונקציונליות (Functional), בדיקות קצה (BVA), ובדיקות שליליות (Negative) |

---

## 2. מטרת המסמך והיקף הבדיקות (Scope)

### מטרת המסמך
מסמך זה מגדיר את תרחישי הבדיקה, תנאי הקדם, נתוני הקלט והתוצאות הצפויות עבור בדיקות קבלה ובדיקות פונקציונליות של אפליקציית ParaBank.

### היקף הבדיקות (Scope)
* **בבדיקה (In-Scope):**
  * הרשמה והזדהות למערכת (`Register`, `Log In`).
  * ניהול חשבונות (`Open New Account`, `Accounts Overview`).
  * העברות כספים (`Transfer Funds`).
  * תשלום חשבונות (`Bill Pay`).
  * איתור תנועות (`Find Transactions`).
  * עדכון פרטי קשר (`Update Contact Info`).
  * בקשת הלוואה (`Request Loan`).
* **מחוץ לבדיקה (Out-of-Scope):**
  * בדיקות עומסים וביצועים (Performance / Load Testing).
  * בדיקות חדירות ואבטחת מידע מעמיקות (Penetration Testing).
  * תאימות לדפדפנים מדור קודם (Legacy Browsers).

---

## 3. סביבת בדיקות והגדרות מקדימות (Test Environment)

* **כתובת המערכת:** סביבת הדמו של ParaBank (`parabank.parasoft.com/parabank`).
* **דפדפנים נתמכים:** Google Chrome / Microsoft Edge (גרסאות עדכניות).
* **איפוס מסד נתונים (Data Reset):** לפני תחילת סבב הרצה מלא, יש לגשת לתפריט **Admin Page** באתר וללחוץ על כפתור **Initialize** (מומלץ לעבוד במצב `JDBC` או `REST JSON`) כדי להבטיח נתוני פתיחה נקיים ועקביים.

---

## 4. תרחישי בדיקה (Test Cases)

| מזהה | מודול | שם התרחיש | סוג בדיקה | תנאים מוקדמים | צעדי הבדיקה (Steps) | תוצאה צפויה (Expected Result) | סטטוס |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-01** | הרשמה (`Register`) | הרשמת משתמש חדש בהצלחה | Positive | המשתמש בעמוד הבית ואינו מחובר | 1. לחיצה על קישור `Register`<br>2. מילוי כל שדות החובה בנתונים תקינים ושם משתמש ייחודי<br>3. לחיצה על כפתור `Register` | נוצר משתמש חדש, המערכת מבצעת כניסה אוטומטית ומציגה את ההודעה `Welcome <username>`. | ⬜ Not Run |
| **TC-02** | הרשמה (`Register`) | ניסיון הרשמה עם שדות חובה ריקים | Negative | המשתמש בעמוד ההרשמה | 1. השארת שדות החובה `First Name` ו-`SSN` ריקים<br>2. מילוי שאר השדות בערכים תקינים<br>3. לחיצה על כפתור `Register` | ההרשמה נחסמת ומוצגות הודעות שגיאה באדום ליד השדות החסרים (`First name is required`, `Social Security Number is required`). | ⬜ Not Run |
| **TC-03** | התחברות (`Login`) | התחברות עם סיסמה שגויה | Negative | המשתמש בעמוד הבית וקיים משתמש רשום במערכת | 1. הזנת שם משתמש קיים בשדה `Username`<br>2. הזנת סיסמה שגויה בשדה `Password`<br>3. לחיצה על `Log In` | הכניסה נחסמת ומוצגת הודעת שגיאה: `The username and password could not be verified`. | ⬜ Not Run |
| **TC-04** | ניהול חשבון (`Open Account`) | פתיחת חשבון חיסכון (`SAVINGS`) חדש | Positive | משתמש מחובר עם חשבון עו"ש (`CHECKING`) בעל יתרה חיובית | 1. לחיצה על `Open New Account`<br>2. בחירת סוג חשבון `SAVINGS`<br>3. בחירת חשבון מקור להעברת סכום המינימום<br>4. לחיצה על `Open New Account` | נפתח חשבון חיסכון חדש עם מספר חשבון ייחודי ומוצגת הודעת האישור `Account Opened!`. | ⬜ Not Run |
| **TC-05** | העברות (`Transfer Funds`) | העברת כספים תקינה בין שני חשבונות | Positive | למשתמש יש לפחות 2 חשבונות פעילים ויתרה מספקת בחשבון המקור | 1. לחיצה על `Transfer Funds`<br>2. הזנת סכום תקין (למשל `100`) בשדה `Amount`<br>3. בחירת חשבון מקור וחשבון יעד שונים<br>4. לחיצה על `Transfer` | מוצג אישור העברה (`Transfer Complete!`), היתרה בחשבון המקור קטנה ב-100 והיתרה בחשבון היעד גדלה ב-100. | ⬜ Not Run |
| **TC-06** | העברות (`Transfer Funds`) | ניסיון העברת סכום שלילי או קלט לא מספרי | Negative / BVA | משתמש מחובר בעמוד `Transfer Funds` | 1. הזנת ערך שלילי (`-50`) או טקסט (`abc`) בשדה `Amount`<br>2. לחיצה על `Transfer` | המערכת חוסמת את ההעברה ומציגה הודעת שגיאה על הזנת סכום לא תקין. | ⬜ Not Run |
| **TC-07** | תשלום חשבונות (`Bill Pay`) | תשלום חשבון תקין למוטב | Positive | משתמש מחובר עם יתרה חיובית בחשבון | 1. לחיצה על `Bill Pay`<br>2. מילוי פרטי המוטב ומספר חשבון זהה בשדות `Account` ו-`Verify Account`<br>3. הזנת סכום לתשלום ולחיצה על `Send Payment` | מוצג אישור תשלום (`Bill Payment Complete`), והסכום מנוכה מיתרת החשבון שנבחר. | ⬜ Not Run |
| **TC-08** | תשלום חשבונות (`Bill Pay`) | אי-התאמה בין מספר חשבון לאימות חשבון | Negative | משתמש מחובר בעמוד `Bill Pay` | 1. מילוי כל הפרטים הנדרשים<br>2. הזנת מספר חשבון שונה בשדה `Verify Account` לעומת `Account`<br>3. לחיצה על `Send Payment` | התשלום נחסם ומוצגת הודעת שגיאה: `The account numbers do not match`. | ⬜ Not Run |
| **TC-09** | איתור תנועות (`Find Transactions`) | חיפוש תנועה לפי סכום מדויק | Positive | קיימת לפחות תנועה אחת בחשבון המשתמש | 1. לחיצה על `Find Transactions`<br>2. בחירת החשבון הרלוונטי<br>3. הזנת סכום של תנועה קיימת תחת `Find by Amount` ולחיצה על `Find Transactions` | מוצגת טבלת תוצאות (`Transaction Results`) המציגה את התנועה התואמת לסכום שהוזן. | ⬜ Not Run |
| **TC-10** | עדכון פרטים (`Update Contact Info`) | עדכון מספר טלפון וכתובת של המשתמש | Positive | משתמש מחובר למערכת | 1. לחיצה על `Update Contact Info`<br>2. שינוי ערכי השדות `Address` ו-`Phone #`<br>3. לחיצה על `Update Profile` | מוצגת הודעה `Profile Updated`, והנתונים החדשים נשמרים בעת כניסה חוזרת למסך. | ⬜ Not Run |
| **TC-11** | הלוואות (`Request Loan`) | אישור בקשת הלוואה תקינה | Positive | משתמש מחובר עם יתרה המספיקה לכיסוי המקדמה (`Down Payment`) | 1. לחיצה על `Request Loan`<br>2. הזנת סכום הלוואה (`500`) ומקדמה (`100`)<br>3. לחיצה על `Apply Now` | הבקשה מאושרת (`Loan Request Processed` - סטטוס `Approved`), ונפתח חשבון הלוואה חדש ב-`Accounts Overview`. | ⬜ Not Run |
| **TC-12** | הלוואות (`Request Loan`) | דחיית בקשת הלוואה עקב מקדמה גבוהה מהיתרה | Negative / BVA | משתמש מחובר בעמוד `Request Loan` | 1. הזנת סכום הלוואה (`10000`) ומקדמה הגבוהה מהיתרה הקיימת בחשבון (`5000`)<br>2. לחיצה על `Apply Now` | הבקשה נדחית (סטטוס `Denied`) ומוצגת הודעה על חוסר ביתרה מספקת למקדמה. | ⬜ Not Run |

---

## 5. הנחיות להרצת הבדיקות

1. **הכנת סביבה:** ודא שאיפסת את הנתונים דרך `Admin Page -> Initialize` לפני תחילת הריצה.
2. **עדכון סטטוסים:** במהלך ההרצה, עדכן את עמודת הסטטוס בטבלה ל-`✅ Pass` או `❌ Fail`.
3. **דיווח באגים (STR):** במקרה של כישלון (`Fail`), פתח Issue בלשונית **Issues** ב-GitHub עם פירוט צעדי השחזור, תוצאה בפועל, תוצאה צפויה וצילום מסך.
