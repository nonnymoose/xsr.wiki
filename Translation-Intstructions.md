# Steps:
WIP
**DO NOT USE YET**


***

## Modify plaintext variables
Here is a list of variables that need to be translated directly:
* `$outfile`
* string in `sub usage`
* All `die` messages
* All `warn` messages
* "Watermark" string in `sub finish`
* lines printing to `STDOUT` at:
  * `Wait here if user wants to edit the images`
  * Approx. line 132 (starting countdown)
  * Strings in `@realbuttons`
  * String in `sub getrealbutton`
  * `<title>` tag in HTML header (Approx. line 195)
  * Approx. line 292, string of html tags: need to translate "Type: " at the end