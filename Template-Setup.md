The template presentation requires slides with specific labels, and certain slide templates may require text boxes with specific names. The requirements for each are outlined below. 

Slide labels should match the section headers below. For example, a Verse slide should have the label "Verse" and two textboxes. One textbox should be named "Verse" or "Text" and the second textbox should be named "Caption" or "Reference"

Text elements *must* contain the text `[TEXT]`. We will replace `[TEXT]` with the content from the outline when generating the presentation.

# Title
|Possible Element Names   |Description   |
|---|---|
|Title|The main title|
|Subtitle|The subtitle|
# Point
|Possible Element Name   |Description   |
|---|---|
|_any_|The content. Searches for a single text box, no name required.|
# Verse
|Possible Element Names   |Description   |
|---|---|
|Text, TextElement, Verse|The main verse content |
|Caption, Reference|The verse reference |

# Quote
|Possible Element Names   |Description   |
|---|---|
|Text, TextElement, Quote|The main quote content |
|Caption, Reference, Author, Quote Author|The author of the quote |

# Blank
Blank slides have no special requirements for slide elements, and will be copied as-is.
