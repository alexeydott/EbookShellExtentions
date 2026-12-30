# EbookShellExtentions<sup>*</sup>
[Русский](#русский) · [English](#english) · [GitHub Releases](https://github.com/alexeydott/EbookShellExtentions/releases/latest) · [Changelog](CHANGELOG.md)


## Русский

<strong>*</strong> Да, я знаю, что правильно — EbookShellExten<strong>s</strong>ions. Но пусть опечатка будет фишкой.

Набор расширений оболочки для работы с книгами в Проводнике.

Просматривайте обложки, читайте аннотации, изменяйте сведения о книгах прямо в Проводнике.

**Windows 10 / 11 · x64 · FB2 · FBZ · FB2.ZIP · EPUB**

[Скачать установщик](https://github.com/alexeydott/EbookShellExtentions/releases/latest/download/ebookshellextentions-setup.exe) · **Версия 1.0.0.191** · [Сайт](https://alexeydott.github.io/EbookShellExtentions/index.html) · [Справка](https://alexeydott.github.io/EbookShellExtentions/Help.ru.html) · [Сообщить об ошибке](https://github.com/alexeydott/EbookShellExtentions/issues)<br>
[Отчёт VirusTotal (\*\*)](https://www.virustotal.com/gui/file/109c64ce521b33dd750d4986c949ceed7a238de64739edb84e3cc70501bb11c9)
<!-- vt-ru -->

> \*\* Антивирусы отметили установщик версии 1.0.0.191 как потенциально опасный. Я не добавляю в плагин вредоносный код или скрытые функции и считаю срабатывание ложным. Если сомневаетесь, не устанавливайте плагин.

<!-- /vt-ru -->

<p><a href="docs/images/cover.jpg"><img width="31%" alt="Узнайте книгу по обложке" src="docs/images/cover.jpg"></a> <a href="docs/images/preview.jpg"><img width="31%" alt="Прочитайте аннотацию" src="docs/images/preview.jpg"></a> <a href="docs/images/book.jpg"><img width="31%" alt="Исправьте сведения" src="docs/images/book.jpg"></a> </p>

### Как пользоваться

| Что вы хотите сделать | Как это сделать |
| --- | --- |
| Видеть обложки FB2 и EPUB вместо значков | Выберите «Вид → Крупные значки». |
| Быстро узнать, что за книга | Наведите указатель на файл или откройте область сведений клавишами <kbd>Alt + Shift + P</kbd>. |
| Показать ISBN в отдельной колонке | В режиме «Таблица» щёлкните правой кнопкой мыши по заголовку колонки, выберите «Подробнее…» и отметьте **ISBN**. |
| Прочитать аннотацию | Нажмите <kbd>Alt + P</kbd>, выберите книгу и дважды щёлкните по обложке в области просмотра. |
| Исправить название, авторов, серию или обложку | Нажмите <kbd>Alt + Enter</kbd> и откройте вкладку «Книга». Кнопка «Применить» сохраняет изменения в файле. |
| [Исправить сразу несколько книг](docs/images/batch.jpg) | Выделите книги и откройте вкладку «Книга» через <kbd>Alt + Enter</kbd>. Звёздочка отмечает разные значения. Измените только нужные поля и нажмите «Применить». Обложки сохранятся. |
| Проверить обновления | На вкладке «Книга» нажмите «Инфо..» или значок ⓘ и выберите **Проверить обновления**. В английском окне эта ссылка называется **Check for updates**. |
| Настроить язык, жанры, запасную обложку и шаблоны | Щёлкните правой кнопкой по книге и выберите **EbookShellExtentions → [Настройки плагина…](https://alexeydott.github.io/EbookShellExtentions/Help.ru.html#settings)**. В Windows 11 полное меню открывается по <kbd>Shift + F10</kbd>. |
| Читать главы в предпросмотре | В настройках откройте **[Предпросмотр](https://alexeydott.github.io/EbookShellExtentions/Help.ru.html#preview-settings)**, включите список глав и нажмите **Применить**. Кнопка «Оглавление и фрагменты» появится в Проводнике и в окне смыслового поиска. |
| Найти текст в главе | Щёлкните в тексте и нажмите **Ctrl+F**. **F3** и **Shift+F3** переключают совпадения. Кнопка **ab** ищет слово целиком. **Esc** закрывает поиск. |

### Смысловой поиск по книгам

Помните сюжет, но забыли название? Опишите его своими словами, например *школьники расследуют кражу в музее*.

1. Щёлкните правой кнопкой по книге и выберите **EbookShellExtentions → Смысловой поиск по книгам**. Если меню не видно, нажмите <kbd>Shift + F10</kbd>.
2. Для книг на русском языке выберите **rubert-tiny2** и нажмите **Скачать / обновить**. Модель скачивается отдельно. Книги и запросы остаются на компьютере.
3. Через **Обзор…** выберите папку с книгами и нажмите **Обновить индекс**. Для начала достаточно названий и аннотаций. Чтобы искать и в главах, включите **Весь текст** перед обновлением.
4. Введите запрос и нажмите **Найти**. Поиск охватывает все папки, добавленные для этой модели.

Чтобы найти что-то похожее на любимую книгу, щёлкните по ней правой кнопкой в добавленной папке и выберите **EbookShellExtentions → Найти похожие книги**.

[![По запросу «школьники расследуют кражу в музее» найдено 25 книг. Справа обложка и аннотация первой книги.](docs/images/semantic-search.png)](docs/images/semantic-search.png)

[Первый поиск и примеры запросов](https://alexeydott.github.io/EbookShellExtentions/Help.ru.html#semantic) · [Папка базы](https://alexeydott.github.io/EbookShellExtentions/Help.ru.html#semantic-database) · [Обновление по расписанию](https://alexeydott.github.io/EbookShellExtentions/Help.ru.html#semantic-schedule)

### Поиск Windows, переименование и преобразование

В индексируемой папке введите в поиск Проводника фразу из книги. [Windows Search](https://alexeydott.github.io/EbookShellExtentions/Help.ru.html#search) ищет по тексту FB2, FBZ и EPUB.

Выделите книги, нажмите <kbd>Shift + F10</kbd> и откройте **EbookShellExtentions**.

- **Переименовать по тегам** — составьте имена из автора, серии и названия. Перед массовой правкой сравните старые и новые имена. [Примеры шаблонов](https://alexeydott.github.io/EbookShellExtentions/Help.ru.html#rename-examples)
- **Преобразовать** — создайте EPUB из FB2 или FB2 из EPUB, сохраните книги в PDF или HTML. Оригиналы останутся на месте. [Поддерживаемые форматы](https://alexeydott.github.io/EbookShellExtentions/Help.ru.html#export)
- **Шаблоны конвертации** — выберите профиль, чтобы сразу создать копии. Для PDF и HTML плагин запомнит выбор отдельно. [Как настроить профили](https://alexeydott.github.io/EbookShellExtentions/Help.ru.html#convert-profiles)

### Правка через Проводник

Выделите одну или несколько книг FB2 и EPUB, нажмите <kbd>Alt + Enter</kbd> и откройте вкладку «Подробно». Например, чтобы переименовать серию и сохранить номера томов, измените только «Название ряда» и нажмите «Применить». В области сведений доступные для правки поля можно изменить прямо в папке.

[Какие свойства Windows соответствуют полям книги](https://alexeydott.github.io/EbookShellExtentions/Help.ru.html#propstore)

### Установка и обновление

1. Скачайте файл `ebookshellextentions-setup.exe` по ссылке «Скачать установщик» выше.
2. Запустите установщик и следуйте подсказкам. После установки откройте папку с книгами в Проводнике.

Если приложения ещё используют прежнюю версию, установщик покажет их список. Сохраните работу и при необходимости выберите **Перезапустить приложения**. Для Windows Search есть отдельный флажок.

Если Проводник остался на прежней версии, дождитесь окончания копирования файлов и перезапустите его через Диспетчер задач. Версию загруженного плагина можно посмотреть по кнопке «Инфо..» (ⓘ). Язык этого окна зависит от региональных настроек Windows.

Для файлов `.fb2.zip` используйте вкладку «Книга». Обычные ZIP-архивы открываются как прежде.

Только для личного использования.

## English

<sup>*</sup> <em>Yeah, I know—you’re right. It’s EbookShellExtensions. Let’s just call the typo a feature.</em>

Shell extensions for managing books in File Explorer.

Browse covers, read descriptions and edit book details right in Windows File Explorer.

**Windows 10 / 11 · x64 · FB2 · FBZ · FB2.ZIP · EPUB**

[Download installer](https://github.com/alexeydott/EbookShellExtentions/releases/latest/download/ebookshellextentions-setup.exe) · **Version 1.0.0.191** · [Website](https://alexeydott.github.io/EbookShellExtentions/en.html) · [Help](https://alexeydott.github.io/EbookShellExtentions/Help.en.html) · [Report a bug](https://github.com/alexeydott/EbookShellExtentions/issues)<br>
[VirusTotal report (\*\*)](https://www.virustotal.com/gui/file/109c64ce521b33dd750d4986c949ceed7a238de64739edb84e3cc70501bb11c9)
<!-- vt-en -->

> \*\* Antivirus software flagged the installer for version 1.0.0.191 as potentially unsafe. I don’t add malicious code or hidden features to the plugin, and I believe this is a false positive. If in doubt, don’t install the plugin.

<!-- /vt-en -->

<p><a href="docs/images/cover.jpg"><img width="31%" alt="See the cover" src="docs/images/cover.jpg"></a> <a href="docs/images/preview.jpg"><img width="31%" alt="Read the description" src="docs/images/preview.jpg"></a> <a href="docs/images/book.jpg"><img width="31%" alt="Edit the details" src="docs/images/book.jpg"></a> </p>

### How to use it

| What you want to do | How to do it |
| --- | --- |
| See FB2 and EPUB covers instead of icons | Choose **View → Large icons**. |
| Identify a book at a glance | Hover over the file or press <kbd>Alt + Shift + P</kbd> to open the Details pane. |
| Show ISBN in its own column | In Details view, right-click a column header, choose **More…** and select **ISBN**. |
| Read the description | Press <kbd>Alt + P</kbd>, select a book and double-click its cover in the preview pane. |
| Edit the title, authors, series or cover | Press <kbd>Alt + Enter</kbd> and open the **Book** tab. **Apply** saves changes to the file. |
| [Edit several books at once](docs/images/batch.jpg) | Select the books and press <kbd>Alt + Enter</kbd> to open **Book**. An asterisk marks differing values. Edit only the fields you want to change, then click **Apply**. Covers stay unchanged. |
| Check for updates | On the **Book** tab, click About.. or the ⓘ icon, then **Check for updates**. If a newer version is available, confirm the download and installation. |
| Customize the language, genres, fallback cover and templates | Right-click a book and choose **EbookShellExtentions → [Plugin settings…](https://alexeydott.github.io/EbookShellExtentions/Help.en.html#settings)**. On Windows 11, press <kbd>Shift + F10</kbd> for the full menu. |
| Read chapters in the preview pane | In **[Preview](https://alexeydott.github.io/EbookShellExtentions/Help.en.html#preview-settings)**, enable the chapter list and click **Apply**. The **Contents and excerpts** button appears in both File Explorer and the semantic search window. |
| Find text in a chapter | Click the chapter text and press **Ctrl+F**. Use **F3** and **Shift+F3** to move between matches, **ab** to match whole words and **Esc** to close the search bar. |

### Semantic book search

Remember the plot but forgot the title? Describe it in your own words, such as *schoolchildren investigate a theft at a museum*.

1. Right-click a book and choose **EbookShellExtentions → Search books by meaning**. If you don’t see the menu, press <kbd>Shift + F10</kbd>.
2. For books in English, select **all-MiniLM-L6-v2** and click **Download / update**. The model is a separate download. Your books and queries stay on your computer.
3. Click **Browse…**, choose a folder of books and click **Refresh index**. Start with titles and descriptions. To search chapters too, select **Full text** before refreshing.
4. Type your query and click **Search**. The search covers all folders indexed with this model.

To find books like a favorite, right-click it in a folder you’ve indexed and choose **EbookShellExtentions → Find similar books**.

[![The Russian query for schoolchildren investigating a museum theft returns 25 books, with a cover and description on the right.](docs/images/semantic-search.png)](docs/images/semantic-search.png)

[First search and examples](https://alexeydott.github.io/EbookShellExtentions/Help.en.html#semantic) · [Database location](https://alexeydott.github.io/EbookShellExtentions/Help.en.html#semantic-database) · [Scheduled updates](https://alexeydott.github.io/EbookShellExtentions/Help.en.html#semantic-schedule)

### Windows Search, renaming and conversion

In an indexed folder, type a phrase from a book into File Explorer’s search box. [Windows Search](https://alexeydott.github.io/EbookShellExtentions/Help.en.html#search) searches the text of FB2, FBZ and EPUB books.

Select your books, press <kbd>Shift + F10</kbd> and open **EbookShellExtentions**.

- **Rename** books by author, series and title. Compare old and new names before applying a batch rename. [Template examples](https://alexeydott.github.io/EbookShellExtentions/Help.en.html#rename-examples)
- **Convert** FB2 to EPUB and back, or export books to PDF or HTML. The originals stay in place. [Supported formats](https://alexeydott.github.io/EbookShellExtentions/Help.en.html#export)
- **Conversion templates** let you pick a profile and create copies immediately. The plugin remembers separate choices for PDF and HTML. [Customize profiles](https://alexeydott.github.io/EbookShellExtentions/Help.en.html#convert-profiles)

### Editing in File Explorer

Select one or more FB2 and EPUB books, press <kbd>Alt + Enter</kbd> and open the **Details** tab. To rename a series while keeping each volume number, change only **Series name** and click **Apply**. You can also edit supported fields directly in the Details pane.

[How Windows properties map to book fields](https://alexeydott.github.io/EbookShellExtentions/Help.en.html#propstore)

### Installation and updates

1. Use the **Download installer** link above to get `ebookshellextentions-setup.exe`.
2. Run the installer and follow the prompts. Open your books folder in File Explorer.

If apps are still using the previous version, Setup lists them. Save your work and choose **Restart applications** if needed. Windows Search has a separate checkbox.

If File Explorer still shows the old version, wait for file transfers to finish and restart Windows Explorer in Task Manager. Click About.. or the ⓘ icon to see the version currently loaded. The language of this window follows your Windows regional settings.

For `.fb2.zip` files, use the **Book** tab. Ordinary ZIP archives work as usual.

For personal use only.
