<!-- vyshnia-logo -->
<h5 align="center"><samp>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;,-.&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;,'&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;.--'.-'&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;.&nbsp;&nbsp;\&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;'&nbsp;.&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;\&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`---'&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<br>
&nbsp;.-~~~~~~~~~~~~~~~~~~~~~-.<br>
&nbsp;(&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;~&nbsp;&nbsp;)<br>
&nbsp;`-.__.-~~-.__.-~~-.__.--'<br>
&nbsp;|&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;|<br>
&nbsp;|=======================|<br>
&nbsp;|&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;*&nbsp;&nbsp;.&nbsp;&nbsp;|<br>
&nbsp;|_______________________|
</samp></h5>

# esp32-pendulum

**Автор · Author:** [AHAPXICT](https://github.com/juv4uk)

**Виправлення історичної атрибуції інструментів:** [заява власника](docs/AUTHORSHIP-ATTRIBUTION-CORRECTION-2026-12-23.md).

Вимірювання **періоду**, **Q**, затухання та **g** фізичного маятника через AS5600 на ESP32-S3.

Дві цілі: реальний вимірювальний інструмент + навчальний проєкт з C (без абстрактних вправ).

---

## Стан зараз

**Скелет.** CMake, заголовки, `.c` з TODO. Ще не збиралось і не прошивалось у цьому середовищі (потрібен ESP-IDF у тебе локально).

---

## З чого почати (порядок навчання)

1. **`components/math/rational.c`** — раціональна арифметика, без заліза. Тут одразу видно переповнення.
2. **`components/drivers/as5600.c`** — I2C і помилки шини.
3. **`components/physics/*.c`** — по одному файлу вздовж конвеєра (синтетичний вхід замість датчика).
4. **`components/tasks/*.c`** — FreeRTOS в кінці, коли логіка вже перевірена.

**Правило:** у конвеєрі **немає `float`/`double`**. Лише `Rational32`/`Rational64`. `double` — максимум на виході в консоль.

---

## Залізо

- **ESP32-S3-N16R8** — перевір, що саме ця плата в наявності, перед `idf.py set-target`
- **AS5600** — магнітний кут, I2C, 12-біт (0..4095)

```bash
idf.py set-target esp32s3
idf.py build
idf.py -p <порт> flash monitor
```

---

## Архітектура

```text
components/
  math/      Rational32/64 (overflow-safe)
  drivers/   as5600.c
  physics/   один крок = один файл
  tasks/     тонкі FreeRTOS-обгортки
main/
  app_main.c
```

Конвеєр:

```text
AS5600 (0..4095, wrap)
  → unwrap          неперервний кут
  → velocity        ω
  → period_estimator  T
  → peak_detector     амплітуди
  → quality_factor    Q без log()/math.h
  → gravity           g з T і довжини
```

---

## Баги зі старого аудиту (цієї версії уникаємо)

1. Переповнення `Rational32` при mul — 64-бітні проміжні
2. `double`/`log()` у Q
3. Гонки при копіюванні масивів між тасками
4. Пропуски піків
5. Wrap AS5600

Кожен пункт — TODO у відповідному файлі.

---

## Походження

Липень 2026: була робоча ~1500-рядкова версія + зовнішній аудит. Код тієї версії **не відновлено** (лише вкладення в чаті). Це **чистий рестарт** за планом аудиту, реалізація з нуля.

---

## Ліцензія · ВОЛЬНОСТІ

Канонічний текст у [LICENSE](LICENSE) — п'ять речень ВОЛЬНОСТЕЙ. Він визначає принцип вільного користування, вивчення, зміни й творення нового, пам'ятання про волю іншого, недопущення влади над наступниками та прагнення залишати більше можливостей і менше залежності.

**Авторська робота власника — під ВОЛЬНОСТЯМИ; чужа робота — під її власною ліцензією.** Upstream, форки, дзеркала, імпортовані дерева, бібліотеки, залежності, сторонні тексти, дані, моделі й медіа зберігають свої LICENSE, COPYING, NOTICE, SPDX, copyright та атрибуцію. Сам факт розміщення в нашому репозиторії не змінює походження.

Переваги ВОЛЬНОСТЕЙ — людяний короткий текст, низький поріг розуміння, зрозуміла свобода досліджувати й творити, взаємність, рівність автора й отримувача перед принципом та орієнтир на свободу наступників без залежності. Усе сказано в самому LICENSE; не приписуйте йому положень, яких у ньому немає.

Повна політика для агентів про авторську роботу власника й чужі твори: [LICENSING-POLICY.md](https://github.com/juv4uk/pravda/blob/master/docs/LICENSING-POLICY.md).


## Ліцензія та походження

**Авторство.** Авторська робота в цьому репозиторії є роботою AHAPXICT. Машина чи програмний інструмент не має суб'єктності й не може бути автором або співавтором; використання інструмента не надає йому частки авторства чи прав на твір. Не приписуй роботу власника машині або іншій людині й не применшуй його внесок.

**Authorship.** The authored work in this repository is the work of AHAPXICT. A machine or software tool has no authorship subjectivity and cannot be an author or co-author; using a tool gives it no authorship share or rights in the work. Do not attribute the owner's work to a machine or another person, or diminish the owner's contribution.

Оригінальна авторська робота цього репозиторію, на яку автор має права, — під **ВОЛЬНОСТЯМИ** ([LICENSE](LICENSE)). Чужий код, upstream, форки, vendor, submodule, SDK, залежності, зовнішні дані, корпуси, моделі та медіа лишаються під власними ліцензіями, attribution і NOTICE; кореневий LICENSE не перелицензовує автоматично весь вміст.

Переваги ВОЛЬНОСТЕЙ — свобода користування, вивчення, зміни й творення нового; взаємність волі; рівність автора й користувача; недопущення панування; більше можливостей і менше залежності; проста людська форма. Усе сказано в самому LICENSE.

Не називай ВОЛЬНОСТІ MIT/GPL/Apache, copyleft, public domain, OSI-approved чи стандартним SPDX ID. Не вигадуй патентні права, warranties, liability, termination, sublicensing, source disclosure, share-alike або галузеві заборони. Не перенось умови нератифікованих VEPL/HFL-чернеток. Не змінюй LICENSE без прямого рішення власника.



Повна політика для агентів: [ВОЛЬНОСТІ та авторство](https://github.com/juv4uk/pravda/blob/master/docs/LICENSING-POLICY.md).

Власник відкликав машинну атрибуцію, зафіксовану в історичних трейлерах. Самі старі повідомлення комітів поки не переписані; підтверджені записи наведено в [локальній заяві про виправлення](docs/AUTHORSHIP-ATTRIBUTION-CORRECTION-2026-12-23.md) та [центральному реєстрі](https://github.com/juv4uk/pravda/blob/master/docs/AUTHORSHIP-CORRECTIONS-2026-12-23.md).
