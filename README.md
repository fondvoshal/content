# Содержимое сайта БФ «ВОШАЛ»

Здесь хранится то, что фонд меняет в панели управления сайта <https://fondvoshal.github.io/>: файл с текстами,
проектами и настройками (`data.json`) и загруженные фотографии (`media/`).

- Файлы записывает панель управления. Вручную их менять не нужно.
- Каждое сохранение — отдельная запись в истории. Любую прежнюю версию можно вернуть в панели: «Доступ и журнал».
- `access.json` — ключ панели, запертый паролем панели.
- На сайт попадают только `data.json`, `access.json` и фотографии из `media/`; любые другие файлы не публикуются
  (см. `.github/workflows/publish.yml`).
- QR-код, ссылка на оплату и номера WhatsApp здесь не хранятся и отсюда не берутся: они заданы в самом сайте.

---

Content of the site of the «VOSHAL» charity foundation, written by the site's control panel. Only `data.json`,
`access.json` (the panel's key locked with the panel's password) and the pictures in `media/` are published;
payment details are not taken from this repository.
