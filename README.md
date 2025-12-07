<h1 align="center">
 <a href="http://thor.angel-lm.com">
    <picture>
      <source height="80" media="(prefers-color-scheme: dark)" srcset="doc/logo_dark.svg">
      <img height="80" alt="Thor" src="doc/logo_light.svg">
    </picture>
  </a>

 <br>

 <a href="http://thor.angel-lm.com/">
     <img src="https://img.shields.io/badge/сайт-thor.angel--lm.com-red?logo=htmx">
 </a>
 <a href="http://thor.angel-lm.com/worldwide/">
     <img src="https://img.shields.io/endpoint?url=https://angel-lm.com/thor/thor-counter.php">
 </a>
 <a href="http://thor.angel-lm.com/forums/">
     <img src="https://img.shields.io/endpoint?url=https://angel-lm.com/thor/forum-counter.php&color=orange">
 </a>
 <a href="https://discord.com/invite/a5dSVqSUK5">
     <img src="https://img.shields.io/discord/1189278202514907166?label=discord&logo=discord">
 </a>
 <a href="https://creativecommons.org/licenses/by-sa/4.0/legalcode">
     <img src="https://img.shields.io/github/license/angellm/Thor">
 </a>
</h1>

<p align="center">
 <em><b>Thor</b> — полностью открытый роботизированный манипулятор с 6 степенями свободы, напечатанный на 3D-принтере. Создан, чтобы быть доступным и недорогим. Идеален для обучения, makers, энтузиастов робототехники. Высота в растянутом состоянии — 625 мм, грузоподъёмность до 750 г (с захватом). Конфигурация yaw-roll-roll-yaw-roll-yaw — классика промышленных роботов.</em>
</p>

<p align="center">
 <img src="doc/banner.png" width="800">
</p>

## ✨ Ключевые особенности (декабрь 2025)

- 🧩 **Рождён открытым**: спроектирован только в open-source софте (FreeCAD, KiCAD, GRBL, RepRap Firmware, ROS2).
- 🕊️ **Выпущен открытым**: все файлы под лицензией CC-BY-SA-4.0.
- 💰 **Очень дешёвый**: полная сборка ≤ 350 € (в 2025 году реально 300–380 € с пневмозахватом).
- 📚 **Идеален для обучения**: уже используется в школах и университетах по всему миру (сотни успешных кейсов).
- 🧰 **Управляется G-code**: тот же язык, что у 3D-принтеров и ЧПУ — легко интегрировать.
- 🐳 **Полная поддержка ROS2**: готовые пакеты с Docker, MoveIt2, Gazebo-симуляция.

## 📦 Структура репозитория
- `freecad-src` – исходники 3D-моделей в FreeCAD
- `mods` – модификации и улучшения от сообщества
- `stl` – готовые STL для печати
- `step` – STEP-файлы для CAD

## 🔗 Связанные репозитории
- [**Thor-ROS**](https://github.com/AngelLM/Thor-ROS) — ROS2 + MoveIt2 пакеты
- [**ThorControlPCB**](https://github.com/AngelLM/ThorControlPCB) — плата-шилд на Arduino Mega
- [**Asgard**](https://github.com/AngelLM/Asgard) — основное ПО управления (самое удобное в 2025)

## 🚀 Как начать (прямо сейчас, декабрь 2025)

1. **Читай документацию** — лучшая в мире: http://thor.angel-lm.com/documentation/
2. **Печать деталей** — бери STL из репозитория (всё влезает на 220×220 мм)
3. **Закупи железо** — актуальный BOM 2025: http://thor.angel-lm.com/documentation/bom/
4. **Сборка робота** — видео + интерактивные инструкции: http://thor.angel-lm.com/documentation/assembly/
5. **Электроника и проводка** — подробный гайд: http://thor.angel-lm.com/documentation/electronics/
6. **Прошивка** — выбирай RRF (рекомендую) или GRBL: http://thor.angel-lm.com/documentation/firmware/
7. **Управление** — ставь Asgard (это просто космос): http://thor.angel-lm.com/documentation/control-software/

## 🧠 Технические характеристики (актуально на 2025)

- Степеней свободы: 6 (yaw-roll-roll-yaw-roll-yaw)
- Высота в растянутом виде: 625 мм (без захвата)
- Грузоподъёмность: до 750 г (реально 400–600 г с хорошим захватом)
- Моторы: шаговые Nema17
- Передаточный механизм: напечатанные cycloidal редукторы + ремни GT2
- ПО: FreeCAD, KiCAD, GRBL, RepRap Firmware, ROS2

## 📚 Дополнительные ресурсы

- 🌐 Официальный сайт: https://thor.angel-lm.com
- ❓ FAQ: https://thor.angel-lm.com/faq/
- 💬 Форум сообщества: https://thor.angel-lm.com/forums/
- 💬 Discord (самое активное место в 2025): https://discord.com/invite/a5dSVqSUK5

## 🤝 Вклад в проект

Все приветствуются! Если хочешь улучшить дизайн, документацию, код — открывай Issue или Pull Request.

## 📜 Лицензия

Creative Commons Attribution-ShareAlike 4.0 International (CC-BY-SA-4.0)  
Можешь использовать, модифицировать, продавать — только указывай авторство и распространяй под той же лицензией.

## 🎥 Лучшие видео 2025 года

[![Смотреть на YouTube](https://img.youtube.com/vi/F2CDeHrFr2k/0.jpg)](https://www.youtube.com/watch?v=F2CDeHrFr2k)  
(Основное презентационное видео)

[![Смотреть на YouTube](https://img.youtube.com/vi/e0BGN1eIjiI/0.jpg)](https://www.youtube.com/watch?v=e0BGN1eIjiI)  
(Полная сборка 2025 с Asgard v2)

[![Смотреть на YouTube](https://img.youtube.com/vi/nDCN46trJvs/0.jpg)](https://www.youtube.com/watch?v=nDCN46trJvs)  
(Thor рисует картину — просто огонь)