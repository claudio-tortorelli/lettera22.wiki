# Short intro to Lettera22
Lettera22 is not a normal word processing software: it forces the writer to a "rigorous" flow path of the document. It takes inspiration from the traditional flow of software development, where the document undergoes a transformation process that takes it from original (raw) text to final artifact, in analogy to the processing of the source code which becomes compiled binary.

Sorry but it is mainly a "personal use" tool, so no sources or translated tutorial are provided at this moment (excluding this page and Wiki).

# Hello World!
Lettera22 can be considered a "document compiler" so, from IT practice, it is necessary to start with a Hello World! which has the dual purpose of illustrating the basic functions and verifying the correct functioning of the software.

Start Lettera22...

![](https://www.claudiotortorelli.it/helloworld/01.jpg)

1. click on the "new document" icon

![](https://www.claudiotortorelli.it/helloworld/02.jpg)

2. in the console, the lower window where all the log and status messages are shown, the following string will appear "input the document name:"

![](https://www.claudiotortorelli.it/helloworld/03.jpg)

3. enter the name of the file that will contain the new text, for example "Hello-world", and press enter. Note: the name of the file is the identifier that will accompany the text during all subsequent creation and management, for this reason it must be chosen critically (better if the characters '-' and '_' are used instead of spaces).

![](https://www.claudiotortorelli.it/helloworld/04.jpg)

4. the new file is created in the default "textworks" folder (where are stored raw texts and metadocs) and is automatically opened in the editor.

![](https://www.claudiotortorelli.it/helloworld/05.jpg)

5. for now the text includes only the header with the default options. Leaving aside for the moment the meaning of the tags included in the header, click on the parsing icon to generate the XML metadoc.

![](https://www.claudiotortorelli.it/helloworld/06.jpg)

6. finally click on the icon that starts the compilation of the document, to see it in its HTML format inside the default browser in the system.

![](https://www.claudiotortorelli.it/helloworld/07.jpg)

7. Done!

![](https://www.claudiotortorelli.it/helloworld/08.jpg)

# Setup overview
Before starting to write, it is good to check the global options of Lettera22. The options file is in the folder [lettera22 root] \ bin \ lettera22 \ options.txt and can be opened by clicking on this icon

![](https://www.claudiotortorelli.it/helloworld/12.jpg)

The meaning of each option is commented out in the file itself. The online publication of the contents and documents index assumes the configuration of an FTP space and a domain in the options file.

# Options
Lettera22 has two kind of options: 
- globals, included into options.txt file
- local, related to the specific document

Local document options are enabled/disabled using the '#' character at the start of the line.

Supported local options are
- [header]
- [title]
- [subtitle]
- [author]
- [category]
- [place]
- [creation]
- [showPublishDate]
- [showRevision]
- [showRebuildDate]
- [showUnitNumber]
- [abstract]
- [noSummary]
- [introduction]
- [noGlobal]
- [noProcess]
- [dedication]
- [start]

# Documents
A "docRoot" folder is predefined in the package, in which the documents managed by Lettera22 are saved, in the various development phases. In particular, the "newDoc" button creates a new document starting from the template (empty document) asking to define its name in the console window. The new document will be created in the "docRoot \ textWorks" folder and can be edited and parsed from there. Further steps are 
- the "compiling" to final artifact file (e.g. HTML) to "pre_publish" folder 
- the "linking" against other documents (and to website) to "published" folder, where old documents versions too are stored.
Document body's text starts after [start] tag and must include at least a structure element (::<section name>).
Each sub or parent sections are created inserting 0 or more tab space at the start of the line.

## # Document Syntax 
All supported syntax elements are reported in every document header:

![](https://www.claudiotortorelli.it/helloworld/36.jpg)

No customizations are allowed to style and formats.
