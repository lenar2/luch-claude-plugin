---
name: luch-files
description: 'Find, inspect and edit user-authorized files and folders through LUCH-connected devices, with safe
  backups and precise write boundaries. RU: чтение, поиск, редактирование и проверка файлов.'
---

**Public Core 0.1.5 availability gate:** This skill is guidance only. Before invoking an operation, verify that the **currently authenticated Claude host** exposes the exact LUCH tool and that the user has the required scoped grant. If absent or unverified, report `NOT_AVAILABLE` or `NOT_RUN` instead of implying access. No private OWNER LUCH fallback is permitted.

# LUCH Files — explicit local or server filesystem permissions
Use when a user requests a file/folder read, analysis, creation or edit in a device or server connected through LUCH. First discover the available file tools and the target-specific rights.

1. Resolve correct paired device/server and exact file root. Do not infer access from the user's chat attachment or a general skill listing.
2. List/search bounded scope, inspect original and establish version or backup before substantial modifications. Never delete based on title-only heuristics.
3. Writes should be atomically staged where supported; check path traversal/symlink boundaries and avoid private credentials, secret vaults or unrelated directories.
4. Ask confirmation for irreversible deletion, sharing/publication and large batches; verify exact modified file by read-back/checksum.
5. Report `NOT_AVAILABLE` or `DEVICE_OFFLINE` truthfully if no current file provider exists. Server browser temporary downloads must be exported before session release.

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
