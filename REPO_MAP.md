# Lenovo-Y70 — карта репозитория

Изменения Android-приложения для Lenovo Y70 и проверки совместимости. Карта охватывает основные точки входа ветки `main`.

## Где искать по задаче

| Задача | С чего начать |
|---|---|
| Игровой центр | [CALM-LEGION-GAME-CENTER.md](docs/CALM-LEGION-GAME-CENTER.md) → [GameLibrary.java](overrides/ResolutionMasterApp/src/com/moto/resolutionmaster/GameLibrary.java) → [GameLibraryPolicyTest.java](tests/GameLibraryPolicyTest.java) |
| Интеграция Motorola | [MOTOROLA-BINDER-RECOVERY.md](docs/MOTOROLA-BINDER-RECOVERY.md) → [MotorolaBinderFailurePolicyTest.java](tests/MotorolaBinderFailurePolicyTest.java) |
| Сборка с изменениями upstream | [patch_upstream_d8.py](scripts/patch_upstream_d8.py) → [build-audit.yml](.github/workflows/build-audit.yml) |

## Дерево ключевых файлов

- [.github/workflows/](.github/workflows)
  - [build-audit.yml](.github/workflows/build-audit.yml)
- [docs/](docs)
  - [CALM-LEGION-GAME-CENTER.md](docs/CALM-LEGION-GAME-CENTER.md)
  - [MOTOROLA-BINDER-RECOVERY.md](docs/MOTOROLA-BINDER-RECOVERY.md)
- [overrides/ResolutionMasterApp/src/com/moto/resolutionmaster/GameLibrary.java](overrides/ResolutionMasterApp/src/com/moto/resolutionmaster/GameLibrary.java)
- [README.md](README.md)
- [scripts/patch_upstream_d8.py](scripts/patch_upstream_d8.py)
- [tests/](tests)
  - [GameLibraryPolicyTest.java](tests/GameLibraryPolicyTest.java)
  - [MotorolaBinderFailurePolicyTest.java](tests/MotorolaBinderFailurePolicyTest.java)

## Как продолжить работу

Чтобы посмотреть остальные отслеживаемые файлы выбранной части проекта, выполните из корня:

```sh
git ls-files -- docs
```

Структура сверена с коммитом `b1eaa68d8adb`. При продолжении в другой ревизии проверьте, какие пути добавились, исчезли или переехали:

```sh
git diff --name-status --diff-filter=ADR -M b1eaa68d8adb HEAD
```

При переносе указанного файла или появлении нового основного модуля обновите его маршрут в этой карте вместе с изменением.
