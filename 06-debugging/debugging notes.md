
# HTML Debugging and Error Correction

## Project Overview

This task focuses on identifying and correcting common HTML errors.

Two HTML files were created:

- incorrect.html – Contains intentionally introduced HTML errors.
- corrected.html – Contains the corrected HTML structure.

## Errors Identified and Corrections Made

### 1. Missing DOCTYPE Declaration
- Error: The document did not contain an HTML5 DOCTYPE declaration.
- Correction: Added `<!DOCTYPE html>` at the beginning of the document.

### 2. Missing Language Attribute
- Error: The HTML element did not specify the document language.
- Correction: Added `lang="en"` to the HTML element.

### 3. Incorrect Semantic Structure
- Error: The footer element was incorrectly used to contain the main webpage content.
- Correction: Replaced it with the main element and placed the footer after the main element.

### 4. Incorrectly Nested Elements
- Error: A div element was placed inside a paragraph element.
- Correction: Moved the div element outside the paragraph.

### 5. Incorrect Heading Hierarchy
- Error: An h4 element was used directly after an h1 heading.
- Correction: Used h2 for the main section headings to maintain a logical heading hierarchy.

### 6. Broken Navigation Links
- Error: Navigation links pointed to nonexistent page names and section IDs.
- Correction: Updated the links to point to valid page names and existing section IDs.

### 7. Missing Image Alternative Text
- Error: The image element did not contain an alt attribute.
- Correction: Added meaningful alternative text describing the image.

### 8. Inappropriate Semantic Element Usage
- Error: The aside element was used for the primary student records section.
- Correction: Replaced aside with section because student records are part of the main webpage content.

### 9. Incorrect Table Headings
- Error: The td element was used instead of th for column headings.
- Correction: Used th elements with appropriate scope attributes.

### 10. Missing Table Closing Tags
- Error: Some table cells and rows were missing closing tags.
- Correction: Added the appropriate closing td and tr tags.

### 11. Invalid Form Input Type
- Error: The email field used type="mail", which is not a valid input type.
- Correction: Changed it to type="email".

### 12. Invalid Form Attributes
- Error: maxlength contained a non-numeric value.
- Correction: Changed maxlength="abc" to maxlength="50".

- Error: The min attribute contained the text "ten" instead of a number.
- Correction: Changed min="ten" to min="0".

### 13. Missing Closing Heading Tag
- Error: The Student Enquiry Form heading did not have a closing h2 tag.
- Correction: Added the missing closing tag.

### 14. Missing Closing Button Tag
- Error: The Submit Form button was missing its closing tag.
- Correction: Added the closing button tag.

### 15. Missing Closing Paragraph Tag
- Error: The contact information paragraph did not have a closing tag.
- Correction: Added the missing closing p tag.

### 16. Incorrect Label Association
- Error: Form labels were not properly associated with their input fields.
- Correction: Added matching for and id attributes to labels and inputs.

## Conclusion

The debugging exercise helped identify common HTML errors related to document structure, semantic elements, navigation, images, forms, tables and heading hierarchy.

The corrected webpage follows proper HTML structure and uses appropriate semantic elements and form attributes.
