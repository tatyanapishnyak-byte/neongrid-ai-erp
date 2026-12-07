# NeonGrid | AI-ERP 53500

NeonGrid היא מערכת ERP לימודית לניהול חנות אלקטרוניקה. ממשק הניהול ב-Base44 מציג את הקטלוג, הלקוחות, הלידים, ההזמנות, החשבוניות והמשימות. הנתונים נשמרים ב-Airtable, תהליכי האוטומציה רצים ב-n8n, ומאגר הידע ב-Qdrant משמש לחיפוש בקטלוג ובמדיניות החנות.

**[פתיחת אפליקציית NeonGrid](https://ai-erp-53500-65ca95c0.base44.app/)**

הכניסה לאפליקציה דורשת חשבון עם הרשאת גישה.

## קובצי הפרויקט

| תיקייה | תוכן |
| --- | --- |
| [workflows](workflows/) | עשרת תהליכי n8n בפורמט JSON, מוכנים לייבוא. |
| [templates](templates/) | [תבנית HTML](templates/invoice-template.html) לחשבונית, לחשבונית מס ולקבלה. |
| [docs](docs/) | מדיניות השירות וקטלוג המוצרים המשמשים את מאגר הידע. |
| [screenshots](screenshots/) | צילומי המסך של עשרת התהליכים. |

## ייבוא והגדרה ב-n8n

1. ייבאו את קובצי ה-JSON והגדירו את החיבורים לשירותים בכל תהליך. בצומתי Airtable בחרו את הבסיס והטבלה שלכם. ב-WF13 החליפו את `appXXXXXXXXXXXXXX` במזהה הבסיס שלכם בשתי כתובות ה-API והגדירו Header Auth ב-Webhook.
2. ב-WF8 בחרו את תיקיית המסמכים ב-Google Drive. ב-WF9 הזינו את מזהה הצ׳אט של בעל החנות במקום `0` בתנאי `If`.
3. הריצו ידנית את WF6 ואת WF7 לטעינת מאגר הידע. השתמשו באותו אוסף Qdrant בצומתי הטעינה והחיפוש. לאחר הגדרת החיבורים אפשר להפעיל את התהליכים האוטומטיים.

## תרחישי הדגמה

1. מחפשים מוצר בקטלוג ומציגים את המחיר ואת הכמות במלאי.
2. שואלים את עוזר החנות ״מה מדיניות ההחזרה של החנות?״. התשובה מבוססת על מדיניות השירות שבמאגר הידע.
3. יוצרים חשבונית ומחפשים את הקישור למסמך ב-Google Drive לאחר הפקת החשבונית.

## תהליכי n8n

### WF1 - Invoice Validation

בודק את פרטי החשבונית, מחשב מע״מ ומקצה מספר מסמך.

![תרשים WF1](screenshots/WF1%20-%20Invoice%20Validation.png)

### WF3 - Lead Intake and Deduplication

קולט לידים ומסמן כפילויות לפי כתובת דוא״ל.

![תרשים WF3](screenshots/WF3%20-%20Lead%20Intake%20and%20Deduplication.png)

### WF4a - Sales Agent - Send Email

מכין הודעת פתיחה לליד, שולח אותה דרך Gmail ומעדכן את מצב הטיפול.

![תרשים WF4a](screenshots/WF4a%20-%20Sales%20Agent%20-%20Send%20Email.png)

### WF4b - Sales Agent - Process Replies

מקבל תשובות בדוא״ל, משייך אותן לליד המתאים ומעדכן את הסטטוס שלו.

![תרשים WF4b](screenshots/WF4b%20-%20Sales%20Agent%20-%20Process%20Replies.png)

### WF5 - Customer Service Agent

עונה ללקוחות ב-Telegram בעברית לפי מדיניות החנות וקטלוג המוצרים.

![תרשים WF5](screenshots/WF5%20-%20Customer%20Service%20Agent.png)

### WF6 - Load Store Policy into RAG

טוען את מדיניות השירות למאגר הידע ב-Qdrant בהפעלה ידנית.

![תרשים WF6](screenshots/WF6%20-%20Load%20Store%20Policy%20into%20RAG.png)

### WF7 - Load Product Catalog into RAG

קורא את קטלוג המוצרים מ-Airtable וטוען אותו ל-Qdrant בהפעלה ידנית.

![תרשים WF7](screenshots/WF7%20-%20Load%20Product%20Catalog%20into%20RAG.png)

### WF8 - Generate Invoice and Upload to Drive

מפיק מסמך HTML לפי סוג החשבונית או הקבלה, מעלה אותו ל-Google Drive ושומר את הקישור ברשומה ב-Airtable.

![תרשים WF8](screenshots/WF8%20-%20Generate%20Invoice%20and%20Upload%20to%20Drive.png)

### WF9 - Manager Agent

עונה לבעלת החנות ב-Telegram על חשבוניות והכנסות לפי נתוני המערכת.

![תרשים WF9](screenshots/WF9%20-%20Manager%20Agent.png)

### WF13 - Dashboard Webhook

מחבר את אפליקציית Base44 ל-n8n לקריאת נתונים, ליצירת רשומות ולשיחה עם עוזר החנות.

![תרשים WF13](screenshots/WF13%20-%20Dashboard%20Webhook.png)
