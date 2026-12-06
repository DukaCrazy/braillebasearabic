
## 2026/12/06 - Version 0.4.0
- Renaming the method from 'confidence test' to 'convert_text_to_braille_data'.
- convert_text_to_braille_data(): Modification of redundant processing, utilizing Braille data already calculated by core_processing_engine(), without altering the final output.
- ReadMe update.

## 2026/11/19 - Version 0.3.3
- Renamed the Translate Group argument from type to output_format for improved API clarity.
- Added output format constants and standardized output format selection across Translate Group methods.
- Added dedicated documentation for Translate Group (0002), including collections, tokenization, conversion rules, and output formats.

## 2026/11/18 - Version 0.3.2
- Renamed the Registry Group argument from type to collection for improved API clarity.
- Added Registry Group constants documentation and usage examples. 
- Added a quick-reference section documenting Registry Group (0001) method signatures and return types. 
- Added dedicated documentation for append_braille_letter_IO(). 
- Added JSON, XML, and CSV import examples for append_braille_letter_IO(). 
- Added references to the **BrailleBaseIO** documentation for external data file creation.

## 2026/11/17 - Version 0.3.1
- Renamed CJK methods and constants to Syllabic.
- Renamed Symbol methods and constants for naming consistency.
- Improved documentation for configure_token(), get_token_size(), and tokenize_text().

## 2026/11/14 - Version 0.3.0
- Renamed translate_text_to_braille() to convert_text_to_braille_data().
- Consolidated Braille conversion outputs into a single method supporting ten return types (0–9).
- Centralized index generation to avoid repeated conversions.
- Standardized data retrieval for all output types, including full data and mirrored Braille.
- Preserved the default behavior: unrecognized types return the standard Braille character list (type 0).
- Reduced the number of methods dependent on the conversion method from 18 to 13.

## 2026/9/6 - Version 0.2.9 Sumary
- Update to the logic that processes uppercase and lowercase characters.

## 2026/08/31 - Version 0.2.7 Summary
- braillebase 0.2.7

## 2026/08/11 - Version 0.1.6 Summary
### Added
- Full implementation of the BrailleBaseOutput module, responsible for generating multiple output formats based on the data processed by braillebase.
### New export methods:
- output_all_json — detailed JSON structure generation.
- output_all_csv — tabular CSV export.
- output_all_xml — formatted and validated XML output.
- output_all_yaml — clean and readable YAML output.
- output_all_markdown — Markdown documentation with organized sections.
- output_all_html — HTML rendering with tables and a standardized layout.
- output_all_txt — plain text output, ideal for logs and quick inspection.
### Improved
- Complete separation of heavy formatting logic, removing duplication and reducing coupling with the main module.
- Standardization of output fields (index, braille, binary, numbering, unicode, reverse).
- Ensured consistency across all formats, including cross‑validation of Unicode and reverse braille cells.
- Enhanced readability of all outputs with consistent indentation and clear data organization.

## 2026/08/11 - Version 0.1.5 Summary
- BrailleBase: Adjustments to the token size definition caused a bug that was not detected in the testing environment but was noticed after the version was released. The inconsistency has been fixed.

## 2026/08/02 - Version 0.1.4 Summary
- braillebase 0.1.4

## 2026/08/02 - Version 0.1.3 Summary
- Table update, addition of new characters, and greek with the UEB standard.

## 2026/08/01 - Version 0.1.3 Summary
- Table update, addition of new characters, and greek with the UEB standard.

## 2026/07/20 - Version 0.1.2 Summary
- braillebase 0.1.2
- Bug fix for the [translate_text_to_reverse braille()] method.
- Update to the HTML generator method [output_all_html()].

## 2026/07/13 - Version 0.1.1 Summary
- Addition of the base reverse Braille.
- Definition of the base architecture.

## 2026/06/23 - Version 0.0.3 Summary
- braillebase 0.0.15

## 2026/06/22 - Version 0.0.2 Summary
- Separating the RTL module for languages like Arabic, Hebrew, and Persian.
- Specific rules for uppercase Latin letters.
- Spelling fix in method names: lettr -> letter

<img src="./img/logo.png" alt="Logo" width="500" height="493">
