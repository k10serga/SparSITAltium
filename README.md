![SparSITAltium: плагін для Altium Designer 25, що виводить Gerber, NC Drill, BOM, Pick and Place, STEP і PDF однією кнопкою](docs/cover.png)

# SparSITAltium: плагін для Altium Designer 25

Плагін виводить робочу конструкторську документацію (РКД) однією кнопкою за вашим OutJob. Безкоштовний, інтерфейс українською. Поточна версія: бета 1.4.11.

**[Отримати інсталятор](https://www.sparsit.com.ua/tools/altium-sparsit/)** · [Інструкція](https://www.sparsit.com.ua/altium/sparsitaltium-plahin-altium-designer/) · [Ліцензія](LICENSE.txt)

## Можливості

| Вкладка | Що робить |
|---|---|
| **Вивід РКД** | Gerber, NC Drill, BOM, Pick and Place, тестові точки, STEP, складальні креслення й один спільний PDF. Пресети є звичайними файлами `.OutJob`. Підтримує варіанти проєкту |
| **Збірка** | Інтерактивний HTML BOM: плата в браузері з підсвіткою позицій і першого виводу |
| **Антени** | Генератор друкованих антен: Pagoda-3, патч, фрактал Серпінського, Shark Fin, меандр |
| **Попереднє розміщення** | Розставляє незакріплені компоненти до трасування: менше перетинів, коротші з'єднання |
| **Розрахунки** | Хвильовий опір і ширина доріжки за струмом |

Перед відправленням на виробництво перевірте Gerber, свердловку, BOM і координати.

## Встановлення

1. Закрийте Altium Designer. Якщо він ще жодного разу не запускався, запустіть його один раз і закрийте.
2. Запустіть `SparSITAltium_setup.exe` (потрібні права адміністратора).
3. Прийміть ліцензійну угоду й виберіть папку. За замовчуванням це `C:\Program Files\Altium\AD25`.
4. Запустіть Altium, відкрийте PCB → Panels → **SparSIT Altium**.

Щоб видалити плагін, запустіть `SparSITAltium_uninstall.exe`. Бібліотеки Altium SDK до пакета не входять: інсталятор бере їх із вашого Altium Designer.

## Розрахунки онлайн

- [Хвильовий опір доріжки](https://www.sparsit.com.ua/tools/pcb-impedance-calculator/)
- [Ширина доріжки за струмом](https://www.sparsit.com.ua/tools/pcb-trace-width-calculator/)
- [Усі інструменти SparSIT](https://www.sparsit.com.ua/tools/)

Помилки та побажання пишіть в [Issues](../../issues). Потрібна плата під ключ? [Послуги SparSIT](https://www.sparsit.com.ua/posluhy/).

Плагін є незалежним розширенням і не пов'язаний з Altium LLC.

---

**English.** SparSITAltium is a free Altium Designer 25 extension (beta 1.4.11, Ukrainian interface). It produces manufacturing outputs from your OutJob in one click and adds project variants, an interactive HTML BOM, a PCB antenna generator, impedance and trace width calculators, and component pre-placement. [Get the installer](https://www.sparsit.com.ua/tools/altium-sparsit/).
