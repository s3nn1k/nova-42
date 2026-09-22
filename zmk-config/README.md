# Конфигурация ZMK для Nova42

Пользовательская конфигурация прошивки ZMK для сплит-клавиатуры Nova42.

## Характеристики

- **Контроллер:** nice!nano v2 (nRF52840)
- **Матрица:** 6 колонок x 4 ряда на половину (COL2ROW)
- **Раскладка:** по 21 клавише на половину (3 ряда по 6 клавиш + 3 под большой палец),
  всего 42
- **Связь:** Bluetooth (сплит между половинами)

## Пины

- **Ряды:** P0.31, P0.29, P0.02, P1.15 (Pro Micro 21, 20, 19, 18)
- **Колонки:** P0.08, P0.06, P0.17, P0.20, P0.22, P0.24 (Pro Micro 0, 1, 2, 3, 4, 5)
- **Особенность левой половины:** ряд 1 переведён с Pro Micro 20 (пин умер на контроллере)
  на 15; вернуть 20 при замене контроллера - см. TODO в `nova42_left.overlay`

## Возможности

- Поддержка ZMK Studio (только левая половина)
- Bluetooth-связь между половинами

## Сборка

### Предусловия

- Установленный
  [Zephyr SDK](https://docs.zephyrproject.org/latest/getting_started/index.html)
- Инструмент west (`pip3 install west`)

### Команды сборки

```bash
# Настроить окружение
export ZEPHYR_SDK_INSTALL_DIR=$HOME/zephyr-sdk-0.17.0
export ZEPHYR_TOOLCHAIN_VARIANT=zephyr

# Левая половина (с ZMK Studio)
west build -d build/nova42_left -b nice_nano//zmk -S studio-rpc-usb-uart -- -DSHIELD=nova42_left -DCONFIG_ZMK_STUDIO=y

# Правая половина
west build -d build/nova42_right -b nice_nano//zmk -- -DSHIELD=nova42_right
```

Готовые `.uf2`-файлы появятся в:

- `build/nova42_left/zephyr/zmk.uf2`
- `build/nova42_right/zephyr/zmk.uf2`

## Прошивка

1. Перевести nice!nano в режим загрузчика (двойное нажатие reset)
2. Дождаться монтирования UF2-диска
3. Скопировать `.uf2`-файл на диск

## Лицензия

MIT
