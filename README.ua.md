# NetHunter App для Wear OS

[English](README.md) | **Українська**

Форк [застосунку Kali NetHunter](https://gitlab.com/kalilinux/nethunter/apps/kali-nethunter-app)
(`com.offsec.nethunter`), адаптований під круглий екран годинника. Розроблявся і перевірявся на
Mobvoi **TicWatch Pro 5** (466×466).

![Головна, меню розділів, Kali Services](docs/screenshots/hero.png)

## Чим відрізняється від версії для телефона

- **Без прямокутної панелі.** Назва розділу стоїть по центру вгорі, над нею кнопка ☰. Заголовок,
  меню опцій і решта застосунку працюють як раніше через приховану панель.
- **Меню розділів згори.** ☰ опускає меню на весь екран замість бічної шухляди (кнопка стає ⌃, щоб
  закрити; закриває також «назад» або свайп). Пункт посередині екрана повнорозмірний і підсвічений,
  пункти до країв зменшуються й пригасають, як у Wear OS. Опції розділу («Settings») це останній
  пункт цього меню.
- **Прокрутка коронкою** з відгуком вібрації, у меню і в кожному розділі.
- **Розмітка під коло**: Home, Kali Chroot Manager, Kali Services, Custom Commands та інші розділи
  тримають вміст у межах круглого екрана; списки масштабуються до центру.
- **Режим AOD.** Власного режиму AOD у застосунку немає, тож при згасанні екрана Wear OS малював
  стандартний годинник поверх розмитої копії застосунку. Тепер показується AOD самого циферблата, а
  пробудження годинника (протягом 5 хвилин) повертає NetHunter.
- Лише портретна орієнтація (без обертання при нахилі); запуск фонових сервісів більше не падає,
  якщо екран засинає під час перевірок root.

![Kali Chroot Manager](docs/screenshots/chroot.png)

## Встановлення

1. Завантажити `NetHunter-Wear-*.apk` з [Releases](../../releases).
2. Якщо стоїть версія застосунку NetHunter зі Store, спершу видалити її
   (`adb uninstall com.offsec.nethunter`): ця збірка підписана іншим ключем.
3. `adb install NetHunter-Wear-2026.3.1.apk`, запустити і дати root.

Застосунку потрібен годинник із root і chroot Kali, див.
[ticwatch-pro5-nethunter](https://github.com/flesh91/ticwatch-pro5-nethunter).

**Підпис.** Налагоджувальні збірки оригіналу підписані ключем `nethunter-debug.jks`, пароль до якого
лежить у публічному репозиторії. Будь-хто може підписати ним «оновлення» й успадкувати root, який
дано застосунку. Тому релізні APK тут підписані приватним ключем.

## Збірка

```bash
./gradlew assembleRelease
```

Релізний APK виходить непідписаним; його треба підписати власним ключем (`zipalign` + `apksigner`).

## Пов'язані репозиторії

- [ticwatch-pro5-nethunter](https://github.com/flesh91/ticwatch-pro5-nethunter): Kali NetHunter на
  TicWatch Pro 5 (монітор-режим і ін'єкція Wi-Fi, Bluetooth, chroot Kali).
- [NetHunter-Terminal-Wear](https://github.com/flesh91/NetHunter-Terminal-Wear): термінал NetHunter,
  адаптований під круглий екран.
- [NetHunter-WatchFace](https://github.com/flesh91/NetHunter-WatchFace): циферблат у тому ж стилі; саме
  його AOD показується, поки відкрито NetHunter.

## Ліцензія

GPL-2.0, як в оригіналі ([LICENSE](LICENSE)). Оригінальний README збережено в
[README.upstream.md](README.upstream.md). Kali Linux і Kali NetHunter є торговими марками OffSec;
це неофіційний форк спільноти.
