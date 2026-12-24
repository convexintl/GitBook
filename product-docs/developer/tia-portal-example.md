[![CONVEX International · Halle S.15](https://convexintl.github.io/assets/readme-banner.svg)](https://convexintl.github.io/)

![CONVEX: International](https://img.shields.io/badge/CONVEX-International-F5B301?style=for-the-badge&labelColor=23282D) ![раздел: Developer](https://img.shields.io/badge/%D1%80%D0%B0%D0%B7%D0%B4%D0%B5%D0%BB-Developer-2F353B?style=for-the-badge&labelColor=F5B301) ![статус: Пример](https://img.shields.io/badge/%D1%81%D1%82%D0%B0%D1%82%D1%83%D1%81-%D0%9F%D1%80%D0%B8%D0%BC%D0%B5%D1%80-6B7280?style=for-the-badge&labelColor=23282D) ![язык: RU](https://img.shields.io/badge/%D1%8F%D0%B7%D1%8B%D0%BA-RU-D99A00?style=for-the-badge&labelColor=23282D) [![BrandKit: Halle S.15](https://img.shields.io/badge/BrandKit-Halle%20S.15-F5B301?style=for-the-badge&labelColor=23282D)](https://convexintl.gitbook.io/halle-s.15/brandkit)

| 🌐 Developer | 🪞 GitLab Pages | 📚 GitBook | 🎨 BrandKit | 🐙 GitHub |
|:---:|:---:|:---:|:---:|:---:|
| [PLC · CPU · IP](https://convexintl.github.io/) | [зеркало сайта](https://convexintl.gitlab.io/) | [инструкции](https://convexintl.gitbook.io/halle-s.15/) | [логотипы и цвета](https://convexintl.gitbook.io/halle-s.15/brandkit) | [convexintl](https://github.com/convexintl) |

![Разделитель CONVEX International](https://convexintl.github.io/assets/readme-divider.svg)

# 🧪 Пример проекта TIA Portal

Образец структуры проекта шкафа в Siemens TIA Portal: контроллер, панель
оператора и сеть устройств. Конкретные адреса, параметры и программа
берутся из карточки проекта — здесь только структура и порядок проверки.

## PLC_1 — CPU 1214C DC/DC/DC

Контроллер SIMATIC S7-1200. В дереве проекта проверяются:

* **Device configuration** — состав CPU и модулей соответствует схеме.
* **Program blocks** — Main [OB1] и блоки программы управления.
* **Data blocks** — данные процесса и параметры.
* **PLC tags** — теги входов, выходов и внутренних переменных.
* **Watch and force tables** — таблицы наблюдения и форсирования для
  отладки сигналов.
* **Online access** — загрузка программы, диагностика, состояние CPU.

## HMI_1 — KTP700 Basic PN

Панель оператора Siemens Basic Panel (WinCC). Проверяются:

* **Screens** — мнемосхемы и экраны управления.
* **Connections** — связь HMI с PLC.
* **HMI tags** — теги панели, связанные с тегами PLC.
* **HMI alarms** — алармы и сообщения оператору.
* После загрузки: экраны, кнопки, алармы и отображение значений.

## Сеть — PROFINET

В Network view устройства шкафа объединены в промышленную сеть:

* PLC, HMI и IO-Link Master как участники PROFINET.
* **IP-план проекта** — адрес каждого устройства назначается по проекту и
  фиксируется в карточке шкафа, а не на публичной странице.
* Имена устройств PROFINET задаются до загрузки конфигурации.
* После включения шкафа: проверка online, диагностика связи, отсутствие
  ошибок по устройствам.

## Порядок настройки

1. Ревизия схемы подтверждена, состав устройств сверен со схемой.
2. Конфигурация CPU, модулей и сети в TIA Portal.
3. IP-план и имена устройств PROFINET.
4. Программа PLC и экраны HMI, теги и алармы.
5. Загрузка в CPU и HMI, проверка online.
6. Проверка функций: входы/выходы, аварийный стоп, HMI, связь по сети.
7. Финальная версия программы и параметры — в архив проекта.

![Разделитель CONVEX International](https://convexintl.github.io/assets/readme-divider.svg)

<details>
<summary><b>🎨 Палитра BrandKit — CONVEX International</b></summary>

![графит](https://img.shields.io/badge/графит-%232F353B-2F353B?style=for-the-badge) ![тёмный](https://img.shields.io/badge/тёмный-%2323282D-23282D?style=for-the-badge) ![жёлтый](https://img.shields.io/badge/жёлтый-%23F5B301-F5B301?style=for-the-badge&labelColor=23282D) ![тёмно-жёлтый](https://img.shields.io/badge/тёмно--жёлтый-%23D99A00-D99A00?style=for-the-badge&labelColor=23282D) ![серый](https://img.shields.io/badge/серый-%236B7280-6B7280?style=for-the-badge)

Графит `#2F353B` · тёмный `#23282D` · жёлтый `#F5B301` · тёмно-жёлтый `#D99A00` · серый `#6B7280`. Шрифт **Noto Sans**, действующий логотип — жёлтый колос: [BrandKit в GitBook](https://convexintl.gitbook.io/halle-s.15/brandkit).

</details>

**CONVEX International · Halle S.15**

[Developer](https://convexintl.github.io/) · [GitLab Pages](https://convexintl.gitlab.io/) · [GitBook](https://convexintl.gitbook.io/halle-s.15/) · [BrandKit](https://convexintl.gitbook.io/halle-s.15/brandkit) · [GitHub](https://github.com/convexintl)

*Электромонтаж · шкафы управления · PLC / SPS · Rittal · Siemens · Schneider Electric · Phoenix Contact · Würth*
