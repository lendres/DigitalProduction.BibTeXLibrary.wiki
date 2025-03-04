# Welcome
The BibTex library is a general-purpose library for working with BibTex files.  It allows the reading and writing of a BibTex file, editing entries, and creating new bibliography entries

## History
### Original Work
**[BibTeXLibrary](https://github.com/BERef/BibTeXLibrary)**\
This is the original library that formed the basis for this work.  It is a bibliography parser that reads the entries out of a BibTex file.

The author of the current work is grateful for this open-source contribution to the community.

### Conversion to Bibliography Editor
**[BibTeX-Library](https://github.com/lendres/BibTeX-Library)**\
The original library did a great job of creating a BibTex parser.  However, it was not actively maintained.  While working on this forked version of the library, a few bugs were found, and it was determined that additional feature support was required.  As development work continued, the decision was made to break from capability with the original library.  It was clear that pull requests were unlikely to be accepted, and removing the backward capability requirement created more options for design improvements.

The objective of these modifications is to prepare the library for use in an application for maintaining a BibTeX file (see [BibTeX Manager](https://github.com/lendres/BibTeX-Manager)).  To achieve this, the original library was upgraded from a bibliography parser into a full-featured bibliography editor.

#### Additions
This library greatly expanded the capabilities of the original library.  It added support for:
- Full document support.  The original library parsed the file and returned the entries (`BibEntry`s) as a list.  This library creates a `Bibliography` to expand the capability from simply parsing a file to interactively working with a complete bibliography.
- Bibliography writing.  The previous library only parsed the bibliography file (reading).  This adds write functionality.
- Formatted writing.  This allows control over the output format.
- A header to the bibliography file.  The header is read, stored, and written with the bibliography file, preserving it.
- String constant support.  It is common practice to use string constants in bibliography files.  This addition allows these string constants to be read (internal to the file or from outside files), understood, and maintained.

### This Library
**[This Library](https://github.com/lendres/DigitalProduction.BibTeXLibrary)**\
A version of the Bibliography Editor that updates to newer .Net platforms and is used for a Maui-based BibTeX file manager (see [BibTeX Maui Manager](https://github.com/lendres/BibTex-Manager-Maui)).

