<p align="center">
  <img src="assets/icon.png" alt="STORM SUITE" width="128" height="128"/>
</p>

<h1 align="center">STORM SUITE</h1>

<p align="center">
  <img src="https://img.shields.io/badge/%D0%9F%D0%BB%D0%B0%D1%82%D1%84%D0%BE%D1%80%D0%BC%D0%B0-Windows-3b82f6?style=for-the-badge" alt="Платформа Windows"/>
  <img src="https://img.shields.io/badge/%D0%A1%D1%82%D0%B5%D0%BA-Python_%26_PyQt6-10b981?style=for-the-badge&logo=python&logoColor=white" alt="Стек Python & PyQt6"/>
  <img src="https://img.shields.io/badge/%D0%9A%D0%B0%D1%82%D0%B5%D0%B3%D0%BE%D1%80%D0%B8%D1%8F-ROM_Hacking_Suite-8b5cf6?style=for-the-badge" alt="Категория ROM Hacking Suite"/>
  <img src="https://img.shields.io/badge/%D0%9C%D0%BE%D0%B4%D1%83%D0%BB%D0%B8-HEX_%2F_Tile_%2F_Dictionary-06b6d4?style=for-the-badge" alt="Модули HEX / Tile / Dictionary"/>
  <img src="https://img.shields.io/badge/%D0%98%D0%BD%D1%82%D0%B5%D1%80%D1%84%D0%B5%D0%B9%D1%81-Unified_Launcher_%26_Themes-ec4899?style=for-the-badge" alt="Интерфейс Unified Launcher & Themes"/>
  <img src="https://img.shields.io/badge/%D0%A0%D0%B5%D0%BB%D0%B8%D0%B7-Standalone_EXE-f59e0b?style=for-the-badge" alt="Релиз Standalone EXE"/>
</p>

## Описание

**STORM SUITE** - профессиональная комплексная экосистема инструментов для ромхакинга, объединяющая три специализированные утилиты в едином программном пакете. В состав комплекса входят продвинутый бинарный редактор **STORM HEX EDITOR** с инспектором данных и вкладочным интерфейсом, визуальный редактор графики и тайлов **STORM TILE MANAGER** для работы с ресурсами ROM-файлов, а также **STORM GAME DICTIONARY** для создания таблиц символов и редактирования игрового текста. Все компоненты связаны общим лаунчером, единой системой тем и централизованными настройками.


<details>
<summary><strong>Скриншоты интерфейса</strong></summary>

<p align="center">
  <img src="assets/screenshots/game_dictionary_day.png" alt="Интерфейс комплекса STORM SUITE - game_dictionary_day" width="900"/>
</p>
<p align="center">
  <img src="assets/screenshots/game_dictionary_midnight.png" alt="Интерфейс комплекса STORM SUITE - game_dictionary_midnight" width="900"/>
</p>
<p align="center">
  <img src="assets/screenshots/game_dictionary_settings.png" alt="Интерфейс комплекса STORM SUITE - game_dictionary_settings" width="900"/>
</p>
<p align="center">
  <img src="assets/screenshots/hex_editor_day.png" alt="Интерфейс комплекса STORM SUITE - hex_editor_day" width="900"/>
</p>
<p align="center">
  <img src="assets/screenshots/hex_editor_midnight.png" alt="Интерфейс комплекса STORM SUITE - hex_editor_midnight" width="900"/>
</p>
<p align="center">
  <img src="assets/screenshots/hex_editor_settings.png" alt="Интерфейс комплекса STORM SUITE - hex_editor_settings" width="900"/>
</p>

</details>

## Происхождение и форки

**STORM SUITE** создан как единая рабочая среда для ромхакинга, объединяющая три профильных инструмента (бинарный HEX-редактор, редактор графических тайлов и утилиту таблиц символов) под управлением общего лаунчера с единой системой тем и централизованной конфигурацией.

## Описание технологического стека

- **Язык программирования**: Python для обработки бинарных образов ROM, тайловой графики и таблиц символов.
- **Графический интерфейс**: PyQt6 с поддержкой вкладок, визуальных редакторов и единого переключения тем.
- **Поставка**: сборка в виде самостоятельного исполняемого файла `.exe` для Windows.

## Ключевые возможности

- **STORM HEX EDITOR**: продвинутый бинарный редактор с инспектором данных и поддержкой работы во вкладках для анализа и правки ROM-файлов.
- **STORM TILE MANAGER**: визуальный редактор графических ресурсов (тайлов), извлекаемых непосредственно из образов ROM.
- **STORM GAME DICTIONARY**: специализированный инструмент для составления таблиц символов (кодировок) и работы с игровым текстом.
- **Общий лаунчер**: единая точка запуска и навигации между всеми входящими в пакет утилитами ромхакинга.
- **Единая система тем и настроек**: согласованное визуальное оформление и общие пользовательские параметры для всех программ экосистемы.

## Поддерживаемые платформы и форматы

- **Windows (готовый релиз)**: автономный исполняемый файл формата `.exe` с интегрированным лаунчером всех модулей.
- **Десктопный стек Python и PyQt6**: технологическая основа пользовательского интерфейса и прикладной логики пакета.

## Установка и запуск

- **Исполняемый файл (Windows)**: скачайте релизный пакет формата `.exe` (`STORM_SUITE*.exe`) из раздела Releases и запустите его напрямую без дополнительной установки зависимостей.
- **Работа через лаунчер**: выберите нужный инструмент (`STORM HEX EDITOR`, `STORM TILE MANAGER` или `STORM GAME DICTIONARY`) в общем окне запуска - темы и настройки применяются ко всем модулям автоматически.

## Благодарности

- **Программы и утилиты**: STORM HEX EDITOR, STORM TILE MANAGER и STORM GAME DICTIONARY, объединённые в единую экосистему STORM SUITE.
- **Технологии и библиотеки**: язык программирования Python и графический инструментарий PyQt6.
- **Форматы и сервисы**: бинарные образы ROM, графические тайловые ресурсы и таблицы кодировок игровых текстов.
- **Дизайн-система и экосистема**: общий лаунчер STORM SUITE с единой системой тем и синхронизированными настройками.

## Локализация и описание на 16 языках

<details>
<summary><strong>Deutsch</strong></summary>

<div>

**Professionelles ROM-Hacking-Toolkit, das HEX-Editor, Tile-Manager und Spieltext-Wörterbuch in einem einheitlichen Ökosystem vereint.**

- STORM HEX EDITOR: Fortschrittlicher Binaereditor mit Dateninspektor und Tab-Oberfläche.
- STORM TILE MANAGER: Visueller Editor für Grafikressourcen und Tiles direkt aus ROM-Dateien.
- STORM GAME DICTIONARY: Werkzeug zur Erstellung von Zeichentabellen und zur Bearbeitung von Spieltexten.
- Gemeinsamer Launcher, einheitliches Theme-System und synchronisierte Einstellungen für alle Programme.

Laden Sie die ausführbare .exe-Datei aus den Releases herunter und starten Sie den Launcher direkt unter Windows.

</div>

</details>

<details>
<summary><strong>English</strong></summary>

<div>

**A professional ROM hacking toolkit unifying a HEX editor, visual tile manager, and game text dictionary into one cohesive ecosystem.**

- STORM HEX EDITOR: Advanced binary editor featuring a data inspector and tabbed interface.
- STORM TILE MANAGER: Visual editor for graphic resources and tiles extracted from ROM files.
- STORM GAME DICTIONARY: Dedicated utility for building character tables and working with game text.
- Unified launcher, shared theme system, and synchronized settings across all suite tools.

Download the standalone .exe release asset from Releases and launch it directly on Windows.

</div>

</details>

<details>
<summary><strong>Español</strong></summary>

<div>

**Un conjunto profesional de herramientas para ROM hacking que integra editor HEX, gestor visual de tiles y diccionario de texto en un solo ecosistema.**

- STORM HEX EDITOR: Editor binario avanzado con inspector de datos e interfaz por pestanas.
- STORM TILE MANAGER: Editor visual de recursos graficos y tiles extraidos de archivos ROM.
- STORM GAME DICTIONARY: Utilidad para crear tablas de caracteres y trabajar con texto de videojuegos.
- Lanzador comun, sistema de temas unificado y configuracion compartida para todas las herramientas.

Descarga el archivo ejecutable .exe desde la seccion Releases y ejecutalo directamente en Windows.

</div>

</details>

<details>
<summary><strong>Français</strong></summary>

<div>

**Une suite professionnelle de ROM hacking reunissant editeur HEX, gestionnaire visuel de tuiles et outil de textes de jeu dans un ecosysteme unifie.**

- STORM HEX EDITOR: Editeur binaire avance avec inspecteur de donnees et interface a onglets.
- STORM TILE MANAGER: Editeur visuel de ressources graphiques et de tuiles issues de fichiers ROM.
- STORM GAME DICTIONARY: Utilitaire dedie a la creation de tables de caracteres et a l'edition de textes de jeu.
- Lanceur commun, systeme de themes unifie et parametres partages entre tous les outils.

Telechargez l'executable .exe depuis la section Releases et lancez-le directement sous Windows.

</div>

</details>

<details>
<summary><strong>Italiano</strong></summary>

<div>

**Una suite professionale per il ROM hacking che unisce editor HEX, gestore visuale di tile e dizionario dei testi di gioco in un unico ecosistema.**

- STORM HEX EDITOR: Editor binario avanzato con ispettore dati e interfaccia a schede.
- STORM TILE MANAGER: Editor visuale per risorse grafiche e tile estratti da file ROM.
- STORM GAME DICTIONARY: Strumento per creare tabelle di caratteri e gestire i testi di gioco.
- Launcher comune, sistema di temi unificato e impostazioni condivise per tutte le utility.

Scarica il file eseguibile .exe dalla sezione Releases e avvialo direttamente su Windows.

</div>

</details>

<details>
<summary><strong>Português (Brasil)</strong></summary>

<div>

**Um conjunto profissional de ferramentas para ROM hacking que une editor HEX, gerenciador visual de tiles e dicionario de textos em um unico ecossistema.**

- STORM HEX EDITOR: Editor binario avancado com inspetor de dados e interface em abas.
- STORM TILE MANAGER: Editor visual de recursos graficos e tiles extraidos de arquivos ROM.
- STORM GAME DICTIONARY: Utilitario para criacao de tabelas de caracteres e edicao de textos de jogos.
- Inicializador comum, sistema de temas unificado e configuracoes compartilhadas entre todas as ferramentas.

Baixe o executavel .exe na secao Releases e execute-o diretamente no Windows.

</div>

</details>

<details>
<summary><strong>Tiếng Việt</strong></summary>

<div>

**Bo cong cu ROM hacking chuyen nghiep hop nhat trinh chinh sua HEX, quan ly tile va tu dien van ban game trong mot he sinh thai.**

- STORM HEX EDITOR: Trinh chinh sua nhi phan nang cao voi bo kiem tra du lieu va giao dien dang tab.
- STORM TILE MANAGER: Trinh chinh sua truc quan cho tai nguyen do hoa va tile tu tep ROM.
- STORM GAME DICTIONARY: Cong cu tao bang ma ky tu va xu ly van ban trong tro choi.
- Trinh khoi chay chung, he thong giao dien dong nhat va cai dat dung chung cho toan bo bo cong cu.

Tai tep thuc thi .exe tu muc Releases va chay truc tiep tren Windows.

</div>

</details>

<details>
<summary><strong>Беларуская</strong></summary>

<div>

**Прафесійны набор інструментаў для ромхакінгу, які аб'ядноўвае HEX-рэдактар, менеджар тайлаў і слоўнік гульнявых тэкстаў у адзіную экасістэму.**

- STORM HEX EDITOR: пашыраны бінарны рэдактар з інспектарам даных і падтрымкай укладак.
- STORM TILE MANAGER: візуальны рэдактар графічных рэсурсаў і тайлаў з ROM-файлаў.
- STORM GAME DICTIONARY: інструмент для стварэння табліц сімвалаў і працы з гульнявым тэкстам.
- Агульны лаўнчар, адзіная сістэма тэм і агульныя налады для ўсіх утыліт комплексу.

Спампуйце выканальны файл .exe з раздзела Releases і запусціце яго на Windows без дадатковай налады.

</div>

</details>

<details>
<summary><strong>Русский</strong></summary>

<div>

**Комплексная экосистема для ромхакинга, объединяющая HEX-редактор, визуальный менеджер тайлов и словарь игрового текста в единый пакет.**

- STORM HEX EDITOR: продвинутый бинарный редактор с инспектором данных и поддержкой вкладок.
- STORM TILE MANAGER: визуальный редактор графических ресурсов и тайлов из ROM-файлов.
- STORM GAME DICTIONARY: инструмент для создания таблиц символов и работы с игровым текстом.
- Общий лаунчер, единая система тем оформления и общие настройки для всех утилит пакета.

Скачайте исполняемый файл .exe из раздела Releases и запустите его напрямую в Windows.

</div>

</details>

<details>
<summary><strong>Українська</strong></summary>

<div>

**Професійний набір інструментів для ромхакінгу, що об'єднує HEX-редактор, менеджер тайлів і словник ігрових текстів в єдину екосистему.**

- STORM HEX EDITOR: просунутий бінарний редактор з інспектором даних і підтримкою вкладок.
- STORM TILE MANAGER: візуальний редактор графічних ресурсів і тайлів із ROM-файлів.
- STORM GAME DICTIONARY: інструмент для створення таблиць символів і роботи з ігровим текстом.
- Спільний лаунчер, єдина система тем та загальні налаштування для всіх програм екосистеми.

Завантажте виконуваний файл .exe із розділу Releases та запустіть його безпосередньо у Windows.

</div>

</details>

<details>
<summary><strong>اردو</strong></summary>

<div dir="rtl">

**ROM ہیکنگ کے لیے ایک پیشہ ور ٹول کٹ جو HEX ایڈیٹر، ٹائل مینیجر اور گیم ٹیکسٹ ڈکشنری کو ایک مربوط ماحول میں یکجا کرتی ہے۔**

- STORM HEX EDITOR: ڈیٹا انسپیکٹر اور ٹیب انٹرفیس کے ساتھ جدید بائنری ایڈیٹر۔
- STORM TILE MANAGER: ROM فائلوں سے گرافک ریسورسز اور ٹائلز کی تدوین کے لیے بصری ایڈیٹر۔
- STORM GAME DICTIONARY: کریکٹر ٹیبلز بنانے اور گیم ٹیکسٹ پر کام کرنے کا مخصوص ٹول۔
- تمام یوٹیلیٹیز کے لیے مشترکہ لانچر، یکساں تھیم سسٹم اور مشترکہ سیٹنگز۔

Releases سے .exe فائل ڈاؤن لوڈ کریں اور بغیر کسی اضافی سیٹ اپ کے براہ راست Windows پر چلائیں۔

</div>

</details>

<details>
<summary><strong>العربية</strong></summary>

<div dir="rtl">

**بيئة احترافية متكاملة لتعديل ملفات ROM تجمع بين محرر HEX ومدير البلاطات وأداة نصوص الألعاب في حزمة واحدة.**

- STORM HEX EDITOR: محرر ثنائي متقدم مزود بفاحص بيانات وواجهة متعددة التبويبات.
- STORM TILE MANAGER: محرر مرئي لموارد الرسوميات والبلاطات (Tiles) من ملفات ROM.
- STORM GAME DICTIONARY: أداة لإنشاء جداول المحارف ومعالجة نصوص الألعاب.
- مشغل موحد ونظام سمات وإعدادات مشترك يربط جميع أدوات الحزمة بسلاسة.

قم بتنزيل ملف التنفيذ .exe من صفحة الإصدارات وشغله مباشرة على نظام Windows لبدء استخدام المشغل الموحد.

</div>

</details>

<details>
<summary><strong>हिन्दी</strong></summary>

<div>

**ROM हैकिंग के लिए एक पेशेवर टूलकिट जो HEX एडिटर, विजुअल टाइल मैनेजर और गेम टेक्स्ट डिक्शनरी को एकीकृत करता है।**

- STORM HEX EDITOR: डेटा इंस्पेक्टर और टैब-आधारित इंटरफेस वाला उन्नत बाइनरी एडिटर।
- STORM TILE MANAGER: ROM फाइलों से ग्राफिक संसाधन और टाइल्स संपादित करने का विजुअल एडिटर।
- STORM GAME DICTIONARY: कैरेक्टर टेबल बनाने और गेम टेक्स्ट पर काम करने का विशेष टूल।
- सभी प्रोग्राम के लिए साझा लॉन्चर, एकीकृत थीम सिस्टम और सिंक्रोनाइज्ड सेटिंग्स।

Releases से .exe फाइल डाउनलोड करें और बिना किसी अतिरिक्त सेटअप के सीधे Windows पर चलाएं।

</div>

</details>

<details>
<summary><strong>বাংলা</strong></summary>

<div>

**রমহ্যাকিংয়ের জন্য পেশাদার টুলকিট, যা HEX এডিটর, টাইল ম্যানেজার এবং গেম টেক্সট ইউটিলিটিকে একটি সমন্বিত ইকোসিস্টেমে একত্রিত করে।**

- STORM HEX EDITOR: ডেটা ইন্সপেক্টর এবং ট্যাবযুক্ত ইন্টারফেসসহ উন্নত বাইনারি এডিটর।
- STORM TILE MANAGER: ROM ফাইল থেকে গ্রাফিক রিসোর্স ও টাইল সম্পাদনার ভিজ্যুয়াল এডিটর।
- STORM GAME DICTIONARY: ক্যারেক্টার টেবিল তৈরি এবং গেমের টেক্সট নিয়ে কাজ করার ইউটিলিটি।
- ইউনিফাইড থিম এবং শেয়ার্ড সেটিংসসহ একটি সাধারণ লঞ্চারে সব টুলের সমন্বয়।

Releases বিভাগ থেকে .exe ফাইলটি ডাউনলোড করে সরাসরি Windows-এ চালু করুন এবং লঞ্চার থেকে প্রয়োজনীয় টুল বেছে নিন।

</div>

</details>

<details>
<summary><strong>日本語</strong></summary>

<div>

**HEXエディタ、タイルマネージャ、ゲームテキスト辞書を単一のエコシステムに統合したプロ仕様のROMハッキングツール群。**

- STORM HEX EDITOR: データインスペクタとタブインターフェースを備えた高機能バイナリエディタ。
- STORM TILE MANAGER: ROMファイル内のグラフィックリソースやタイルを扱うビジュアルエディタ。
- STORM GAME DICTIONARY: 文字コード表の作成やゲーム内テキストの編集を行う専用ユーティリティ。
- 共通ランチャー、統一テーマシステム、共有設定により全ツールをシームレスに連携。

Releasesからスタンドアロン版 .exe ファイルを取得し、Windows上で直接起動してください。

</div>

</details>

<details>
<summary><strong>简体中文</strong></summary>

<div>

**面向 ROM 修改的专业工具套件，将十六进制编辑器、图块管理器和游戏文本词典集成于同一生态系统中。**

- STORM HEX EDITOR: 配备数据检查器和多标签界面的高级二进制编辑器。
- STORM TILE MANAGER: 用于处理 ROM 文件中图形资源和图块的可视化编辑器。
- STORM GAME DICTIONARY: 用于创建字符编码表和处理游戏文本的专用工具。
- 通过统一启动器、统一主题系统和共享设置连接套件中的全部工具。

从 Releases 页面下载独立 .exe 可执行文件，并在 Windows 上直接运行。

</div>

</details>
