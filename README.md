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

Липень 2026: була робоча ~1500-рядкова версія + аудит (ChatGPT). Код тієї версії **не відновлено** (лише вкладення в чаті). Це **чистий рестарт** за планом аудиту, реалізація з нуля.

---

## Ліцензія · ВОЛЬНІСТЬ

Канонічний текст у [LICENSE](LICENSE) — п'ять речень ВОЛЬНОСТІ. Він визначає етичний принцип вільного користування, вивчення, зміни й творення нового, пам'ятання про волю іншого, недопущення влади над наступниками та прагнення залишати більше можливостей і менше залежності.

**Наша оригінальна робота — під ВОЛЬНІСТЮ; чужа робота — під її власною ліцензією.** Upstream, форки, дзеркала, імпортовані дерева, бібліотеки, залежності, сторонні тексти, дані, моделі й медіа зберігають свої LICENSE, COPYING, NOTICE, SPDX, copyright та атрибуцію. Сам факт розміщення в нашому репозиторії не змінює походження.

Переваги ВОЛЬНОСТІ — людяний короткий текст, низький поріг розуміння, зрозуміла свобода досліджувати й творити, взаємність, рівність автора й отримувача перед принципом та орієнтир на свободу наступників без залежності. Це переваги задуму, а не додаткові юридичні умови. Не приписуйте п'яти реченням окремих положень про комерційність, розповсюдження, субліцензування, патенти, copyleft, гарантії, відповідальність, припинення чи сумісність з іншими ліцензіями.

Повна політика для агентів, точні межі авторського внеску, змішані репозиторії та чесні правові обмеження: [VOLNOST-POLICY.md](https://github.com/juv4uk/ecosystem/blob/master/docs/policy/VOLNOST-AND-AUTHORSHIP.md).


## Ліцензія та походження

Оригінальна авторська робота цього репозиторію, на яку автор має права, — під **ВОЛЬНІСТЮ** ([LICENSE](LICENSE)). Чужий код, upstream, форки, vendor, submodule, SDK, залежності, зовнішні дані, корпуси, моделі та медіа лишаються під власними ліцензіями, attribution і NOTICE; кореневий LICENSE не перелицензовує автоматично весь вміст.

Переваги ВОЛЬНОСТІ — свобода користування, вивчення, зміни й творення нового; взаємність волі; рівність автора й користувача; недопущення панування; більше можливостей і менше залежності; проста людська форма. Це цінності, а не юридичні гарантії.

Не називай ВОЛЬНІСТЬ MIT/GPL/Apache, copyleft, public domain, OSI-approved чи стандартним SPDX ID. Не вигадуй патентні права, warranties, liability, termination, sublicensing, source disclosure, share-alike або галузеві заборони. Не перенось умови нератифікованих VEPL/HFL-чернеток. Не змінюй LICENSE/VOLNOST.md без прямого рішення власника.



Повна політика для агентів: [ВОЛЬНІСТЬ та авторство](https://github.com/juv4uk/ecosystem/blob/master/docs/policy/VOLNOST-AND-AUTHORSHIP.md).
