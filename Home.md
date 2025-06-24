Welcome to the bishda.github.io wiki!
from zipfile import ZipFile
import os

# Сайтны үндсэн фолдер
base_dir = "TOPIK_Study_Website"
os.makedirs(base_dir, exist_ok=True)

# HTML агуулга
index_html = """
<!DOCTYPE html>
<html lang="mn">
<head>
    <meta charset="UTF-8">
    <title>TOPIK II 4 Сарын Хөтөлбөр</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
<header>
    <h1>TOPIK II – 4 Сарын Сургалтын Хөтөлбөр</h1>
</header>
<main>
    <section id="month1"><h2>Сар 1 – Суурь тавих</h2><ul>
    <li>Өдөр бүр 20 үг, 1 дүрэм</li>
    <li>Сонсгол – 2 дасгал/7 хоног</li></ul></section>
    <section id="month2"><h2>Сар 2 – Дунд шат</h2><ul>
    <li>1500 үг, дүрэм сайжруулах</li>
    <li>2 эссэ/7 хоног, тестүүд эхлэх</li></ul></section>
    <section id="month3"><h2>Сар 3 – Ахисан шат</h2><ul>
    <li>Mock test хийх, өдөр бүр эссэ</li></ul></section>
    <section id="month4"><h2>Сар 4 – Давтлага</h2><ul>
    <li>Жинхэнэ шалгалтын хэв маягаар</li></ul></section>
</main>
<footer><p>© 2025 TOPIK Master</p></footer>
</body>
</html>
"""

# CSS файл
style_css = """
body { font-family: sans-serif; background: #f0f0f0; margin: 0; }
header { background: #4a90e2; color: white; padding: 20px; text-align: center; }
main { padding: 20px; }
section { background: white; margin-bottom: 20px; padding: 15px; border-radius: 8px; }
footer { background: #222; color: white; text-align: center; padding: 10px; }
"""

# Файлууд үүсгэх
with open(os.path.join(base_dir, "index.html"), "w", encoding="utf-8") as f:
    f.write(index_html)
with open(os.path.join(base_dir, "style.css"), "w", encoding="utf-8") as f:
    f.write(style_css)

# ZIP файл үүсгэх
with ZipFile("TOPIK_Study_Website.zip", "w") as zipf:
    for root, dirs, files in os.walk(base_dir):
        for file in files:
            filepath = os.path.join(root, file)
            zipf.write(filepath, arcname=os.path.relpath(filepath, base_dir))
