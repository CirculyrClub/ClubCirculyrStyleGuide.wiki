This document is a work-in-progress. When finished, following this style guide will be recommended to all users of Circulyr and will be required for PRs to ClubCirculyr repos.

***

* Use correct syntax.
	* Circulyr has syntax for marking enjambment (`/`), do not over- or under-use it.
	* Ending lines with commas is never allowed.
	* Circulyr uses periods to indicate untranscribed syllables. Using them as punctuation is only allowed at the end of a paragraph, and only for a sentence that spans the paragraph break.
	* Question marks and exclamation marks are to be used correctly, do not use them in the middle of a sentence. If the sentence continues on the next line, use only an enjambment mark on the prior line.
	* Semicolon is a reserved character in Circulyr. Where a semicolon would be used in prose, use an em dash in markup. Do not use an em dash at the end of a line.
* It goes without saying, do not publish markup containing typos. For the benefit of transcribers, a reference of common typos is given in [*Appendix A*](https://github.com/CirculyrClub/ClubCirculyrStyleGuide/wiki/Appendix-A:-Common-Typos).
* Prefer British/Commonwealth English spelling in most cases.
	* When an artist's name or that of an album or song appears in Circulyr markup or in a filename, use the artist's preferred spelling.
	* When movements are named (in `[m:]` tags), use the name verbatim from the sheet music or other primary source.
	* When a person's name appears in Circulyr markup, use their preferred spelling.
	* When other proper nouns appear, use the predominant spelling in their place of origin.
	* When writing in another language, in Circulyr markup or in a filename, do not romanise except optionally in translations (`[t:]`).
	* Generally, do not use nonstandard or AAVE spelling, or use unnecessary contractions. Exceptions are given to the following words only, and only if they are pronounced as such. When one of these words has fewer syllables than its full form, the full form must not be used.
		* "wanna" (want to),
		* "gonna" (going to),
		* "gotta" (got to),
		* "ain't" (is not / are not),
		* "'cause" (because),
		* "'round" (around),
		* "'em" (them), and
		* "'til" (until), as below.
	* Miscellaneous spelling preferences:
		* Prefer "whoa" over "woah"; and
		* Prefer "'til" over "till" ("til" is incorrect).
* For title case, capitalise the initial of all words but conjunctions and prepositions, except when one of these is the first word. Always capitalise copulae.
* Use exclamation marks conservatively.
* TODO a- abc def / abc, abc def / abc d-, abc def
* TODO no line / [x2]
* Use words for vocalised numbers, do not use numerals except in metadata.
* When a word is spelled out, use capitals and insert hyphens between each letter.
* Paragraph breaks should reflect the song's temporal structure.
* Do not indicate vocal breaks (`[b:]`) at the start or end of a song or movement.
* A vocal break (`[b:]`) must be included between two movement headers (`[m:]`) where there would otherwise be no non-blank lines.
	* When this occurs, the blank line following the movement header (`[m:]`) should be omitted.