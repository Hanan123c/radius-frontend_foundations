Task 5: Accessibility, Validation and Debugging Challenge

1. Problems Found in broken.html

1. Missing DOCTYPE: The document does not declare HTML5. This can make browsers use quirks mode. I added "<!DOCTYPE html>".

2. Missing language: The HTML element has no language attribute. Screen readers may pronounce content incorrectly. I added "lang="en"".

3. Missing character encoding: The page does not declare UTF-8. I added "<meta charset="UTF-8">".

4. Missing viewport: The page is not configured for mobile screens. I added the viewport meta tag.

5. Missing page title: The browser tab has no meaningful title. I added a descriptive title.

6. Incorrect header structure: A generic div was used as the page header. I replaced it with the semantic "<header>" element.

7. Duplicate main headings: The page has two h1 elements. I used one main heading and changed the workshop heading to h2.

8. Incorrect heading order: The heading jumps from h1 to h4. I changed it to a logical h1, h2 and h3 hierarchy.

9. Missing image alternative text: The image has no alt attribute. I added descriptive alternative text.

10. Incorrectly nested formatting elements: The b and i elements overlap incorrectly. I replaced them with correctly nested strong and em elements.

11. Table has no caption: Users may not understand the table's purpose. I added a caption.

12. Table headings are not marked: The first row uses td instead of th. I added column headings with scope="col".

13. Unclear link text: "Click here" does not explain the link destination. I changed it to "Visit the Mozilla Developer Network".

14. Unsafe new-tab link practice: The link opens a new tab without rel attributes. I added "rel="noopener noreferrer"".

15. Email has no proper label: A span was used instead of a label. I added a label connected to the input using for and id.

16. Incorrect email input: The input uses text instead of email and has no name. I added "type="email"" and "name="email"".

17. Clickable div: A div with onclick was used as a Send control. It is not a proper keyboard-accessible button. I replaced it with a real button inside a form.

18. Undefined JavaScript function: The original Send control calls "send()", but no function is provided. I removed the undefined function and used a standard form submission.

2. Keyboard Testing Notes

I checked that all four website pages open in Chrome and that the registration form and its controls are visible.

I could not complete the full keyboard-only test because I use an Android phone and do not have a physical keyboard. The complete Tab, Shift+Tab, Enter, Space and arrow-key test remains to be performed.

3. Tool Issue and Human Judgment

Tool issue: The W3C validator and Lighthouse audits were not completed during this work, so zero-error validation and accessibility scores have not yet been confirmed.

Human judgment: Choosing meaningful alternative text for images requires understanding the purpose of the image. An automated tool cannot always decide whether an image is informative or decorative.

4. No ARIA Is Better Than Bad ARIA

This means we should use normal HTML elements whenever they already provide the correct meaning and accessibility. Unnecessary or incorrect ARIA can confuse screen readers.

For example, a real button already has button semantics. It does not need an extra role="button".

5. Why aria-expanded Should Not Be Added to a Button That Cannot Open Anything

The aria-expanded attribute tells assistive technology whether a control opens or closes additional content. Adding it to a button that does not open anything gives users incorrect information. It should only be used when the button actually controls expandable content.

6. Repaired File

I created "fixed.html" using semantic HTML, accessible headings, descriptive image text, a properly structured table, meaningful link text, a labeled email field and a real submit button.

