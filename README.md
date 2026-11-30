# Treeva

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/treeva-readme-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/treeva-readme-light.svg">
    <img src="assets/treeva-readme-light.svg" alt="Treeva logo" width="240">
  </picture>
</p>

<p align="center">
  A lightweight, bilingual tree-structure builder for organizing folders, files, and hierarchical projects.
</p>

## Features

- **Six workspace views:** connected tree, columns, top-down organization chart, radial graph, compact outline, and a treemap weighted by visible node count.
- **Diagram navigation:** focus on a branch, fit new diagrams to the screen, collapse branches, and switch layouts without modifying the project.
- **Tree editing:** create, rename, duplicate, move, reorder, and delete nodes.
- **Multi-selection and drag & drop:** manage several branches together.
- **Multiple projects:** keep separate structures in one workspace and compare two projects by full paths, with an optional root-name ignore mode.
- **History:** undo and redo changes.
- **Search and navigation:** search nodes, zoom the workspace, and use the mini-map.
- **Personalization:** Persian and English interface, RTL/LTR direction, light and dark themes, node icons and colors.
- **Import and export:** JSON, TXT, Markdown, XLSX, ZIP, SVG, and PNG, plus print support. PNG, SVG and print follow the four new diagram layouts; data exports keep the hierarchy.
- **Folder structure import:** import directory and file names from a selected folder, with extension-based file colors and icons.

## Getting started

Treeva is a self-contained HTML application. No build step, package installation, backend, or external JavaScript dependency is required.

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Start building your tree.

## Data and privacy

- Project data is saved locally in the browser using local storage.
- Treeva does not send project data to a server.
- Folder import reads names and hierarchy only; it does not read or copy file contents.
- Use the built-in export options to keep a separate backup. Clearing browser site data can remove locally stored projects.

## License

Treeva is distributed under the [MIT License](LICENSE).

---

## فارسی

**Treeva** ابزاری سبک برای ساخت، نمایش و مدیریت ساختارهای درختی پوشه‌ها، فایل‌ها و پروژه‌هاست.

- شش نمای درختی، ستونی، سازمانی، گراف شعاعی، فشرده و نقشه بلوکی (Treemap)
- تمرکز روی شاخه، تنظیم اندازه نما متناسب با صفحه و مقایسه دو پروژه
- افزودن، ویرایش، تکثیر، جابه‌جایی و حذف گره‌ها
- انتخاب چندگانه و جابه‌جایی با کشیدن و رها کردن
- مدیریت چند پروژه، جستجو، بزرگ‌نمایی و نقشه کوچک
- پشتیبانی از فارسی و انگلیسی، راست‌چین و چپ‌چین، تم روشن و تاریک
- خروجی JSON، TXT، Markdown، Excel، ZIP، SVG و PNG و امکان چاپ
- ورود ساختار پوشه‌ها و فایل‌ها بدون خواندن محتوای فایل‌ها

برای اجرا کافی است فایل `index.html` را در مرورگر باز کنید. برنامه به نصب یا راه‌اندازی سرور نیاز ندارد و اطلاعات پروژه را به‌صورت محلی در مرورگر نگه می‌دارد.
