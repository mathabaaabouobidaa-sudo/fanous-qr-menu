# Fanous QR Menu · منيو QR من فانوس

A free, single-page bilingual (Arabic / English) menu for restaurants, cafes and shops. Edit one file, publish, and print the QR code.

قالب منيو مجاني بالعربي والإنجليزي. عدّل ملفاً واحداً، انشر الصفحة، واطبع كود QR.

## How to use · طريقة الاستخدام
1. Edit `menu.json`: name, currency, sections, items and prices (Arabic and English).
   عدّل `menu.json`: الاسم والعملة والأقسام والأصناف والأسعار.
2. Publish the folder with any free static host (for example GitHub Pages: Settings → Pages → deploy from the main branch).
   انشر المجلد على أي استضافة ثابتة مجانية (مثل GitHub Pages).
3. Open the published link. A QR code for that link appears at the bottom of the page; screenshot or print it.
   افتح الرابط، سيظهر كود QR أسفل الصفحة، صوّره أو اطبعه.

## Change colors · تغيير الألوان
Edit the `theme` block in `menu.json` (`bg`, `card`, `text`, `accent`).

## Notes
- The QR code is generated in the browser with the open-source `qrcode-generator` library, loaded from cdnjs. If it can't load, the menu still works.
- No tracking, no accounts, no payments.

## License
MIT. Free to use and modify, including for your clients.

Made by [Fanous Design](https://www.instagram.com/fanous_design.eg/).
