# Мигалка на STM32F103C6 с STM32CubeMX и HAL

Светодиод на PC13 мигает то медленнее, то быстрее. В [основном цикле](src/main.c) задержка между переключениями меняется на 10 мс за шаг. Низкий уровень на PC13 зажигает светодиод, высокий — гасит. Для тактирования используется внутренний генератор HSI.

[Почему после CubeMX прошивка загружалась только с Reset](https://bakineugene.github.io/blog/2025-12-12-Stm32/) — статья о том, как в сгенерированном проекте отключилась отладка и сколько места заняли мигалки на HAL, SPL и CMSIS.

## Сборка

Понадобятся Git, GNU Make и Arm GNU Toolchain для bare-metal (`arm-none-eabi-gcc`, Binutils и newlib-nano). Устанавливать STM32CubeMX для сборки не нужно.

CMSIS-Core, файлы для STM32F1 и драйверы HAL подключены как сабмодули. В [.gitmodules](.gitmodules) для `cmsis` указан SSH-адрес. Чтобы скачать всё по HTTPS, задайте адрес этого сабмодуля локально для клона.

```sh
git clone https://github.com/bakineugene/stm32-f1-cubemx-hal-blink.git
cd stm32-f1-cubemx-hal-blink
git config submodule.cmsis.url https://github.com/STMicroelectronics/cmsis-device-f1.git
git submodule update --init
make -j4
```

В каталоге `build/` появятся `blink.elf`, `blink.hex` и `blink.bin`. С GCC 13.2.1 и оптимизацией `-Og` размер `blink.bin` составил 3628 байт.

Для очистки сборки выполните `make clean`.

## Прошивка через ST-Link V2

Подключите программатор к плате по SWD. Для записи и проверки прошивки через OpenOCD выполните команду

```sh
make flash
```

Если OpenOCD не находит `interface/stlink-v2.cfg`, после сборки можно указать общий конфигурационный файл ST-Link.

```sh
openocd -f interface/stlink.cfg -f target/stm32f1x.cfg \
  -c "program build/blink.bin verify reset exit 0x08000000"
```

## Отладка в STM32CubeMX

Исходная конфигурация сохранена в [blink.ioc](blink.ioc). После генерации проекта исходники перенесены в `src/` и `include/`, а [Makefile](Makefile) настроен на сборку с сабмодулями. Если хотите повторить генерацию, удобнее открыть копию проекта в отдельном каталоге.

В первой версии при запуске прошивки отключались и JTAG, и SWD. Поэтому для следующей прошивки приходилось удерживать Reset.

После [исправления](https://github.com/bakineugene/stm32-f1-cubemx-hal-blink/commit/4dd5437994cb382718158465bc46cf3bdc75b1f8) в `blink.ioc` выбран четырёхпроводный JTAG. В [HAL_MspInit()](src/stm32f1xx_hal_msp.c) вызов `__HAL_AFIO_REMAP_SWJ_NONJTRST()` оставляет доступными и JTAG, и SWD. Если нужен только SWD, в STM32CubeMX достаточно выбрать **System Core → SYS → Debug → Serial Wire**.
