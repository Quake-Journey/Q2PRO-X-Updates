# Q2PRO-X updates

Stable Windows client updates for Q2PRO-X. Open the latest release for the manual update and release notes in English and Russian. The in-game updater is available from Q2PRO-X 1.6.1 HF3.

Обновления стабильной версии Q2PRO-X для Windows. В последнем выпуске доступны архив для ручной установки и описания изменений на русском и английском. Встроенный обновлятор доступен с версии 1.6.1 HF3.

[Latest release / Последний выпуск](https://github.com/Quake-Journey/Q2PRO-X-Updates/releases/latest)

## Q2PRO-X 1.6.2 HF1

После возрождения игрока его тело могло на глазах сменить цвет. Особенно это было заметно на моделях female и cyborg. Теперь подсветка сохраняет цвета выбранной модели, в том числе при раздельной настройке головы, корпуса и конечностей.

When a player respawned, the body left behind could suddenly change color. This was especially noticeable on female and cyborg models. Highlighting now keeps the colors of the displayed model, including custom colors for the head, torso and limbs.

[Windows x64 · 1.6.2 HF1](https://github.com/Quake-Journey/Q2PRO-X-Updates/releases/download/v1.6.2-hf1/q2pro-x-1.6.2-hf1.zip) · [Source / Исходники](https://github.com/Quake-Journey/Q2PRO-X-Source)

## Q2PRO-X 1.6.2 HF2

- В режиме «Модель+части» настройка «Чистые цвета» теперь действует и на оружие в руках других игроков. Если выбрать белый цвет для рейлгана, он станет белым. При выключенной настройке сохранится рисунок текстуры.
- В меню OpenTDM-X списки «Ротация карт» и «Стиль по картам» открываются первым щелчком мыши. Кнопка «Назад» возвращает на предыдущий экран и больше не открывает список повторно.
- Клиент заранее готовит шейдеры подсветки оружия, чтобы избежать рывка при первом появлении соперника в кадре.

- In Model parts mode, Fullbright colors now applies to weapons held by other players. Choose white for the railgun and it will appear white. Turn the option off to keep the weapon texture visible.
- In the OpenTDM-X menu, Map rotation and Style per map now open with a single click. Back returns to the previous screen without reopening the list.
- The client now prepares weapon highlight shaders in advance to prevent a hitch when an opponent first comes into view.

[Windows x64 · 1.6.2 HF2](https://github.com/Quake-Journey/Q2PRO-X-Updates/releases/download/v1.6.2-hf2/q2pro-x-1.6.2-hf2.zip) · [Source / Исходники](https://github.com/Quake-Journey/Q2PRO-X-Source)

## Q2PRO-X 1.6.2 HF3

- Теперь при проверке обновлений из меню видно, какую версию клиент уже скачивает в фоне и сколько процентов загружено. Когда файлы готовы, окно подскажет, что для установки пора закрыть игру.
- Повторное нажатие возвращает открытое окно обновления. Если на GitHub за время загрузки вышла новая версия, в окне остаются номер и список изменений той версии, которая скачивается.
- Исправлена ошибка доступа к writer.lock при одновременном ручном и автоматическом обновлении. Улучшена проверка выхода из игры, когда клиент и обновлятор работают с разными правами.

- Open the update window during a background download to see the version and percentage complete. When the files are ready, the window asks you to close Q2PRO-X to finish installing.
- Opening the updater again brings the existing window to the front. If a newer release appears on GitHub mid-download, the window keeps showing the version and release notes for the download in progress.
- Fixed the writer.lock error when manual and automatic updates overlap. The updater now checks for running clients more reliably when Windows permissions differ.

[Windows x64 · 1.6.2 HF3](https://github.com/Quake-Journey/Q2PRO-X-Updates/releases/download/v1.6.2-hf3/q2pro-x-1.6.2-hf3.zip) · [Source / Исходники](https://github.com/Quake-Journey/Q2PRO-X-Source)
