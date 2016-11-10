# Very Important!!!!!!!!!!!!!!!! TFS does not render samples correctly Please use [official markdown site](http://spec.commonmark.org/dingus/) specification converter to see correct render result.

# Contents at a Glance
1. [List of functionality that is supported by Markdown plugin.](#list-of-functionality-that-is-supported-by-markdown-plugin)
2. [Quick Markdown User Guide](/Simple_MD_Syntax.md)
3. [Support Markdown markup](#support-markdown-markup)
4. [List of options that will be supported in further versions](#list-of-options-that-will-be-supported-in-further-versions)
5. [Plugin use instruction](#plugin-use-instruction)
6. [Console app use instruction](#console-application-use-instruction)
7. [Known issues.](#known-issues)
8. [The differences between our interpretation of markup and other services](#the-differences-between-our-interpretation-of-markup-and-other-services)
9. [Information about testing](#information-about-testing)


# List of functionality that is supported by Markdown plugin

1. Using Style File to setting parameters of the text. [Extarnal link to full specification](/Style_file_specification.md). [External link to Sample file](/Style_file_sample.style)
2. Ability to use your own style file
3. Supported encodings of text files: ANSI, UTF-8, Unicode, UnicodeBigEndian
4. Ability to set custom page parametrs.

# [Quick Markdown User Guide](/Simple_MD_Syntax.md)
# Support Markdown markup

We strive to realese full support to [CommonMark specification](http://spec.commonmark.org/0.26/). In next document we descibe more advanced markdown markup, and full reqierments to this markup. At this moment we support next markdown markup:
- [Setex](/SyntaxMD/Setex_Headings.md) and  [ATX headings](/SyntaxMD/ATX_Headings.md).
- Six differnt types of headers (h1,h2...h6)
- [Link support](/SyntaxMD/Link_Reference_Definition.md)
- [Link to image](/SyntaxMD/Image_Markup.md) that are located in the local computer. (According to the specification, this picture should be inserted into the document.)
- [Fenced](/SyntaxMD/Fenced_Code_Blocks.md) and [Idented Code Blocks](/SyntaxMD/Indented_Code_Blocks.md). Upon detection of this marking is used monospace block of blue colour (by default, colour be changed using the Style file)
- [Bold and Italic text support](/SyntaxMD/Bold_and_Italic.md)
- [Thematic breaks](/SyntaxMD/Thematic_breaks.md)
- [Paragraphs](/SyntaxMD/Paragraphs.md)
- Lists. [List item specification](/SyntaxMD/List_items.md). [Lists specification](/SyntaxMD/Lists.md)
- [Quotes](/SyntaxMD/Quotes.md)
- [Autolinks](/SyntaxMD/Autolinks.md)
- [Backslash escapes](/SyntaxMD/Backslash_escapes.md)

# List of options that will be supported in further versions

- Support of images located on web-servers
- [Support of tables](https://help.github.com/articles/organizing-information-with-tables/)
- [List of features that will be added to style file.](/Style_file_specification.md#list-of-options-that-will-be-supported-in-further-versions)
- Support of header та footer.
- Support of standart macros.
- Page break feture
- Guaranty that next paragraph will not  retreat from the next
- Vertical interval
- Add Go to page links
- Bookmark generation for headers

# Plugin use instruction

To convert a file to a PDF-markdown document, the user should go to the `File-> New Document-> From Markdown ...`.
A dialogue appears where you can add markdown files using the buttons 'Add Files ...'.
If you click on the button `Add Folder ...` you can select the folder from which you want to add markdown files. Will select all files with `.md`.
There is support for Drag & Drop as to this dialogue and in the main window.
When you select the button `Options ...` opens the settings menu. Their user can change your page file and set style file.
By default style file gave with default settings page editable after pressing button `Edit ...`.
To change the current style file you must press `Add` and select the file.

# Console application use instruction

Parameters that supported by console application:

- ` Source_MD ` - the path to markdown файлу (required);
- `  /h, /H, /?  ` - help (optional);
- `/S:Source_STYLE` - the path to style file (optional);
- ` - PDF_DEST ` - the path to result pdf document (optional).
- ` /M:Metriks_DEST ` - the path to the file in wich will be saved the time of converting. (Artemii needs it. In release this feature will disabled)

If the user enters incorrect selector\properties or assigns an incorrect value to properties in style file or use empty file, it will be ignored. In that case we use values from default style file (Build in Resource.dat)
If user enters empty path to pdf document, document will be created in the same folder that markdown file

Comand line sample:
```
"G:\Trunk\_build\Release.x64\MarkdownToPDF.exe" "C:\Users\root\Downloads\test-master\test-master\All_Files_For_AT\2-paragraphs-hard-return-spaces.md" "G:\Auto_test\Save_All\2-paragraphs-hard-return-spaces.pdf" /S:"G:\For test\PDF Editor Debug x64\PluginsData\CSSTemplate.css" /M:"G:\time.txt"
```

# Known issues
- [List of unsopported markdown markup](/UnsupportedFormat.md)
- Консольний додаток не опрацьовує файли закодовані в Unicode і BigEndian пофіксимомо 30.08-02.09
- Внутрішньодокументні лінки не підтримуються замість них створюється порожній лінк. Example
```
[Some tex](#first-header)
```

# The differences between our interpretation of markup and other services

Don't exist one markdown specification. Each developer understands it their own opinion. Exists 4 famous web services that provide markdown rendering feature. There are [GitHub](https://github.com), [Dillinger](http://dillinger.io), [MarkdownPad 2](http://markdownpad.com) and [CommonMark](http://commonmark.org). 
In a process of developing our plugin we found specific markup cases, that will be rendered differently by all 4 sites. In this document "\\\tserver3\Test\Markdown_tests\Markdown_implementations_QA.docx" we described this specific cases and how we will render them

# Information about testing
All test files can be found in `"\\tserver3\Test\Markdown_tests\"`

Time of convertation statistic - `"\\tserver3\Test\Markdown_tests\Часова статистика.xlsx"`