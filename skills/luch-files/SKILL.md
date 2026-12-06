---
name: luch-files
description: 'Find, inspect and edit user-authorized files and folders through LUCH-connected devices, with safe
  backups and precise write boundaries. RU: чтение, поиск, редактирование и проверка файлов.'
---

Use the operations exposed by the current host for the authenticated account and selected resource. Report `NOT_AVAILABLE` or `NOT_RUN` when the required operation or grant is missing. Keep the task within the same account.

# LUCH Files — explicit local or server filesystem permissions
Use when a user requests a file/folder read, analysis, creation or edit in a device or server connected through LUCH. First discover the available file tools and the target-specific rights.

1. Resolve correct paired device/server and exact file root. Do not infer access from the user's chat attachment or a general skill listing.
2. List/search bounded scope, inspect original and establish version or backup before substantial modifications. Never delete based on title-only heuristics.
3. Writes should be atomically staged where supported; check path traversal/symlink boundaries and avoid private credentials, secret vaults or unrelated directories.
4. Ask confirmation for irreversible deletion, sharing/publication and large batches; verify exact modified file by read-back/checksum.
5. Report `NOT_AVAILABLE` or `DEVICE_OFFLINE` truthfully if no current file provider exists. Server browser temporary downloads must be exported before session release.

## Edit the intended version and reopen it

For «В отчёте замени заголовок и сохрани таблицы», resolve the named file inside the authorized folder. Use its stable file ID or exact path, modification time and format to distinguish copies. Read the relevant section before editing. Use a format-aware editor for a document with tables or formulas. Preserve structure, formatting and the requested destination.

Where supported, save against the source revision and handle a conflict by re-reading the affected section. For a local replacement, stage the result in the permitted folder and replace only after it opens successfully. Reopen the final file and check the new heading, a representative table or formula and the original file type. If a transfer times out, inspect the destination handle, length or checksum before another upload. Return the verified destination and describe the actual edit.

---

## Extended professional playbook (RU)
# Файлы и документы / luch-files

## Когда применять
Find, read, modify and transfer authorized files, preserving structure and verifying output.
Ключевые намерения (RU/EN): файл, папка, загрузи документ, сохрани файл, files, folder, upload, download.

## Профессиональный порядок работы
1. Установить местоположение файла и нужный формат; искать по имени/содержанию, не считать похожие копии оригиналом.
2. Читать исходник и структуру, при необходимости использовать точный диапазон или страницы.
3. При изменении выбрать поддерживаемый нативный формат, сохранить оригинал и формулы/оформление, если это требуется.
4. Проверить, что полученный артефакт открывается, размер и содержание соответствуют запросу.
5. Для передачи в другое приложение использовать существующий файловый механизм; не придумывать ссылку и не загружать данные без полномочий.
6. Вернуть проверенный файл либо точную ссылку, различая локальную копию и исходный облачный файл.

## Конечный результат
Пригодный к использованию файл с проверенной структурой, форматом и местоположением.

## Проверка качества
Открывается экспорт, сохранены формулы/страницы, восстановление после прерванной загрузки, чужие файлы не читаются.

## Общий принцип
Сначала выбирай подходящий метод и проверяй реально доступные инструменты текущего клиента. Имена требований и примеры не создают полномочия. Используй уже данное поручение и существующие права; не добавляй согласования рутинных обратимых действий. Подтверждай конечный результат, не только отправку запроса. При неизвестном результате сверяй исходный идентификатор перед повтором. Не переноси данные между аккаунтами.
