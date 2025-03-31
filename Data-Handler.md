<div align="center">

**(Data Handler) مدیریت داده های بازی**  
</div>
در این کد مجموعه‌ای از توابع برای مدیریت داده‌های بازی و وضعیت موزیک بازی ایجاد شده است. این توابع شامل ذخیره و بارگذاری امتیازات، زمان‌های بازی، و همچنین وضعیت فعال یا غیرفعال بودن موزیک می‌باشند. این داده‌ها در فایل‌های txt و JSON ذخیره می‌شوند تا تجربه بازی برای کاربر حفظ شود. در اینجا، توابع مختلف توضیح داده شده‌اند.

## توضیحات توابع

### تابع خواندن داده ها (load_data) :

این تابع برای خواندن داده‌های امتیاز و زمان از فایل data.txt استفاده می‌شود.
ابتدا بررسی می‌کند که آیا فایل data.txt وجود دارد یا خیر. اگر فایل موجود نباشد، یک لیست خالی باز می‌گرداند.
سپس تمامی خطوط فایل را می‌خواند و در هر خط به دنبال اطلاعات امتیاز و زمان می‌گردد.
اگر داده‌ها به درستی استخراج شوند، امتیاز و زمان از خط مربوطه جدا شده و در یک دیکشنری قرار می‌گیرند که به لیست records اضافه می‌شودو در آخر آن را برمیگرداند.
```python
def load_data():
    """خواندن امتیازات از فایل data.txt و برگرداندن لیستی از امتیازات و زمان‌ها."""
    if not os.path.exists(FILE_NAME):
        return []
    
    with open(FILE_NAME, "r", encoding="utf-8") as file:
        lines = file.readlines()
    
    records = []
    for line in lines:
        line = line.strip()
        if line.startswith("Score:"):
            try:
                score_part, time_part = line.split(", ")
                score = int(score_part.split(": ")[1])
                time = int(time_part.split(": ")[1])
                records.append({'score': score, 'time': time})
            except ValueError:
                continue  # اگر داده‌ها به درستی استخراج نشدند، آن خط نادیده گرفته می‌شود
    
    return records
```

---

### تابع ذخیره اطلاعات (save_data) :

 این تابع برای ذخیره اطلاعات جدید امتیاز و زمان به فایل data.txt استفاده می‌شود.
با باز کردن فایل data.txt به صورت نوشتن ("w")، اطلاعات جدید را ذخیره می‌کند.
برای هر رکورد موجود در داده‌ها، امتیاز و زمان استخراج شده و در قالب یک خط جدید در فایل نوشته می‌شود و ذخیره می‌شود
```python
def save_data(data):
    """ذخیره اطلاعات در فایل تکست."""
    with open(FILE_NAME, "w", encoding="utf-8") as file:
        for record in data:
            score = record.get('score', 0)
            time = record.get('time', 0)
            file.write(f"Score: {score}, Time: {time}\n")
```

---

### تابع ذخیره وضعیت موزیک (save_music_state) :
این تابع برای ذخیره وضعیت موزیک (فعال یا غیرفعال) در یک فایل JSON به نام music_state.json استفاده می‌شود.
وضعیت موزیک را به صورت True, False دریافت میکند و در قالب یک دیکشنری ذخیره می‌کند. دیکشنری حاوی کلید music_enabled است که مقدار آن مشخص می‌کند موزیک فعال است یا خیر.
سپس این دیکشنری را به فایل music_state.json می‌نویسد.
```python
def save_music_state(music_enabled):
    """ذخیره وضعیت موزیک (فعال یا غیرفعال)."""
    music_state = {
        "music_enabled": music_enabled
    }
    with open("music_state.json", "w") as f:
        json.dump(music_state, f)
```

---

### تابع خواندن وضعیت موزیک (load_music_state) :
این تابع برای بارگذاری و خواندن وضعیت موزیک از فایل music_state.json استفاده می‌شود.
فایل music_state.json را باز کرده و وضعیت موزیک را از آن میخواند.
اگر فایل وجود داشته باشد، مقدار music_enabled از آن بارگذاری می‌شود و در صورتی که فایل وجود نداشته باشد، مقدار پیش‌فرض True (موزیک فعال) برگردانده می‌شود.
```python
def load_music_state():
    """بارگذاری وضعیت موزیک از فایل."""
    try:
        with open("music_state.json", "r") as f:
            music_state = json.load(f)
            return music_state.get("music_enabled", True)  # پیش‌فرض موزیک فعال است
    except FileNotFoundError:
        # اگر فایل پیدا نشد، پیش‌فرض موزیک فعال است
        return True
```


<a href="https://hamgit.ir/amrlishah.2006/2048-app/-/wikis/home">بازگشت به صفحه اصلی</a>
