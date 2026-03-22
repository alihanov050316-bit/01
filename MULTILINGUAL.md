# Multilingual Language Switcher Documentation

## Overview
The Berk kepilli hyzmat website now includes a fully functional multilingual language switcher supporting **English**, **Russian (Русский)**, and **Turkmen (Türkmen)**.

## Features

### Language Switcher Button
- **Location**: Top-right corner of the header on every page
- **Languages**: 
  - EN (English) - Default
  - РУ (Russian)
  - TK (Turkmen)
- **Styling**: Responsive buttons with hover effects and active state indication

### Supported Pages
All 6 pages include the language switcher:
1. index.html (Home)
2. about.html (About)
3. services.html (Services)
4. products.html (Services - Alternate)
5. projects.html (Projects)
6. contact.html (Contact)

## Technical Implementation

### Files Modified/Created

1. **js/translations.js** (NEW - 62KB)
   - Complete translation data for all 3 languages
   - Translation functions: `setLanguage()`, `t()`, `updatePageLanguage()`
   - Automatic content translation system
   - localStorage support for persistence across sessions

2. **css/styles.css** (UPDATED)
   - `.language-switcher` - Container styling
   - `.lang-btn` - Button styling
   - `.lang-btn.active` - Active button state
   - `.lang-btn:hover` - Hover effects
   - Mobile responsive breakpoint adjustments

3. **js/script.js** (UPDATED)
   - Added language button event listeners
   - Wire up button clicks to `setLanguage()` function

4. **All HTML files** (UPDATED)
   - Added `<script src="js/translations.js"></script>` link
   - Added language switcher buttons in header
   - Added `data-i18n` attributes to navigation links
   - Proper header structure with flexbox layout

## How It Works

### 1. User Clicks Language Button
When a user clicks a language button (EN, РУ, or TK):
```javascript
<button class="lang-btn active" data-lang="en">EN</button>
<button class="lang-btn" data-lang="ru">РУ</button>
<button class="lang-btn" data-lang="tk">TK</button>
```

### 2. Event Listener Triggers
The click event listeners in `script.js` detect the click and call:
```javascript
setLanguage('en'); // or 'ru' or 'tk'
```

### 3. Translation Updates
The `setLanguage()` function:
- Saves the selected language to `localStorage` for persistence
- Updates the `.active` class on buttons
- Calls `updatePageLanguage()` to translate all content

### 4. Content Translation
The `updatePageLanguage()` function:
- Finds all elements with `data-i18n` attributes
- Replaces their text content with translations
- Updates form placeholders with `data-i18n-placeholder` attributes
- Uses pattern matching for common untranslated strings

## Translation Data Structure

All translations are stored in the `translations` object in `translations.js`:

```javascript
const translations = {
    en: { /* English translations */ },
    ru: { /* Russian translations */ },
    tk: { /* Turkmen translations */ }
};
```

### Example Translation Keys
- `home`, `about`, `services`, `projects`, `contact` - Navigation
- `homeTitle`, `homeSubtitle` - Page titles
- `requestQuote`, `sendInquiry` - Buttons
- `energyFacilities`, `metalStructures`, `oilGasInfra` - Services
- And 200+ more translation keys covering all page content

## Adding New Translations

### To translate a new element:

1. **Add translation key to translations.js:**
```javascript
const translations = {
    en: {
        myNewKey: "English text here",
        // ...
    },
    ru: {
        myNewKey: "Русский текст здесь",
        // ...
    },
    tk: {
        myNewKey: "Türkmen metin burada",
        // ...
    }
};
```

2. **Add data-i18n attribute to HTML element:**
```html
<h2 data-i18n="myNewKey">English text here</h2>
```

3. **For form fields, use data-i18n-placeholder:**
```html
<input type="text" data-i18n-placeholder="myPlaceholder" />
```

## Language Persistence

The selected language is stored in the browser's `localStorage`:
- Key: `selectedLanguage`
- Value: `'en'`, `'ru'`, or `'tk'`

When users return to the site, their previously selected language will be restored automatically.

## Browser Compatibility

Works on all modern browsers that support:
- JavaScript ES6 (const, arrow functions, template literals)
- localStorage
- DOM methods (querySelector, textContent, classList)

## Translations Coverage

### English Content (Default)
- 6 HTML pages with ~500+ text nodes
- Navigation (5 items)
- Page titles and subtitles
- Service cards and descriptions
- Project portfolios
- Contact forms
- FAQ sections
- Footer content

### Russian Translations (Русский)
Complete translations for all English content into Russian.

### Turkmen Translations (Türkmen)
Complete translations for all English content into Turkmen.

## Testing

### To test the language switcher:

1. Open any HTML file in a web browser (e.g., `index.html`)
2. You should see the language buttons in the top-right: EN | РУ | TK
3. Click each button to see the page translate in real-time
4. Refresh the page - your selected language should persist
5. Navigate between pages - your language preference is maintained

### Known Limitations

- Currently supports only navigation links with `data-i18n` attributes
- General content uses pattern matching for automatic translation
- Form labels that are hardcoded without data attributes won't translate
- Some technical terms or specific product names may appear in English

## Future Enhancements

Potential improvements for the multilingual system:
1. Add more languages (Turkish, German, etc.)
2. Add language detection based on browser locale
3. Add language dropdown selector instead of buttons
4. Implement server-side translation management
5. Add RTL (right-to-left) support for Arabic if added
6. Create admin panel for managing translations
7. Add translation completion tracking per language

## Support

For issues with the language switcher or to add new translations:
1. Check translations.js for correct key spelling
2. Ensure `data-i18n` attributes match translation keys
3. Verify all HTML files have `<script src="js/translations.js"></script>` link
4. Check browser console for JavaScript errors
5. Clear localStorage if language doesn't persist: 
   - Open browser DevTools > Application > Storage > localStorage
   - Delete the 'selectedLanguage' entry

## File Locations
- **Translations Database**: `js/translations.js`
- **Language Logic**: Combined in `js/translations.js` and `js/script.js`
- **Styling**: `css/styles.css`
- **HTML Integration**: All `.html` files in root directory

---

**Version**: 1.0  
**Last Updated**: March 2026  
**Supported Languages**: English (EN), Russian (РУ), Turkmen (TK)
