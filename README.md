# Clicker test

Тестовая ветка Clicker v0.4 для Arizona RP.

## Установка

Рекомендуемый вариант:

1. Скачать `releases/0.4.0/Clicker-0.4.0-test.zip`.
2. Распаковать содержимое архива в папку `moonloader`.
3. Убедиться, что появились:

```text
moonloader\Clicker.luac
moonloader\ClickerData\assets\shop-icons\*.png
```

4. Запустить игру и открыть Clicker клавишей F10 либо командой `/clicker`.

Ветка `test` использует:

- API `https://venzo.yarnabi.ru/api/v1`;
- настройки `ClickerData\config\settings.ini`;
- manifest `https://raw.githubusercontent.com/SenSeuShka/Clicker/test/version.json`.

Автообновитель заменяет только Lua-файл. При первой установке версии с
иконками нужно один раз установить полный ZIP-bundle, чтобы каталог
`ClickerData\assets\shop-icons` появился локально.

Не публикуйте `settings.ini`, Lua-токены, backup-файлы и содержимое
`ClickerData\updates`.
