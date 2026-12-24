# Changelog
All notable changes to the `luamml` package since the
2025-02-17 will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
this project uses date-based 'snapshot' version identifiers.

## [2026-12-24]
 ### Fixed
  * use `\tag_attr_new:nn` instead of `\tagpdfsetup` in structelemwriter to avoid
    problems if the command is run while tagging is suspended (e.g. at page breaks).
  * Avoid loosing node attributes in some places.

 ### Changed
  * Allow luamml-mathflatten.lua to be used purely by loading the Lua module without TeX side code.

 ### Added
  * Add \luamml_gset_setting:nn to customize flattening behavior.
  * Tag equation numbers in multline.
  * Added Unicode mapping table for OT1 fonts.

## [2026-10-30]
 ### Fixed
  * Use correct name for columnspan
  * Avoid failing if kernel defined operators have non-default definitions

 ### Changed
  * Implement math group flattening to allow introducing groups for MathML
    without affecting typeset output.
  * Automatically generate ActualText in structure element mode when ToUnicode
    mapping in font does not match MathML output.

## [2026-06-18]
 ### Fixed
  * Correctly escape attribute values.

 ### Changed
  * Implement math group flattening to allow introducing groups for MathML
    without affecting typeset output.
  * Automatically generate ActualText in structure element mode when ToUnicode
    mapping in font does not match MathML output.

## [2026-02-27]
 ### Fixed
  * Automatically mark sqrt elements and fraction line as artifacts in SE mode.

 ### Changed
  * Add intent = ':system-of-equations' to equation
  * Remove Lbl structure element around the tag in equation
  * Start MC after math if inserting structure elements.
 
 ### Added
  * Added support to help with correct tagging for intertext.

## [2025-10-20]
 ### Changed
  * Use mtable for equation numbers inserted with \eqno based placement
  * Set attributes on structure elements included with structnum annotations
  * Preserve otherwise unneeded mrow nodes if they have attributes.

## [2025-06-25]
 ### Fixed
  * luamml-amsmath.lua: logic in debug_mtable
  * Add support for subscripts and superscripts on accent nodes
  * Refactor structure element number assignment for labels in tables,
    avoiding double free in nested math.
  
 ### Changed
  * Disable LuaTeX's math flattening by default
  * improved documentation
  
 ### Added
  * Added \luamml_attribute:nnn to associate MathML attributes with math items.

## [2025-03-06]

 * Fix missing characters when hyphenation appears (GH #11)
 * Fix inverted stretch flag for horizontal accents (GH tagging-project#855)
 - Ulrike Fischer, 2025-03-06
 * add class attribute to math environments
 * correct columnalign (take label column into account)
 * add intent :continued-row in split enviroment
 * add intent :system-of-equations to environments
 * temporary patch to \common@align@ending to store the environment name
 * start some debugging functions (variable debugmtable)
 * correct columnspacing
 * add intent :pause-medium between columns
  
## 2025-02-21

- Ulrike Fischer, 2025-02-21
  * change intent :equationlabel to :equation-label and 
  :noequationlabel to :no-equation-label
  

## 2025-02-17

### Changed
- Ulrike Fischer, 2025-02-17
  * moved all patches into latex-lab
  * added sockets to luamml.dtx
  * changed handling of tags/labels: empty tags produces a row too and have an intent
  * corrected small bugs 

- Ulrike Fischer, 2024-11-29
  luamml-structelemwriter.lua: moved the actualtext for e.g. stretched braces from the structure element to the mc-chunk.

- Ulrike Fischer, 2024-03-03
  luamml.dtx: add plug for mbox socket to correctly annotate them in math.

- Ulrike Fischer, 2024-11-29
  luamml-structelemwriter.lua: use structnum instead of label when stashing. 
