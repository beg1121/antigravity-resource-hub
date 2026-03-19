# MVC Isolation Rules

## 1. Logic Separation
- **Presentation Layer**: No complex logic should exist in the view (e.g., JSP, HTML templates).
- **Business Logic**: Must reside in the Model or dedicated Service/Logic layers.
- **Controller**: Keep controllers "thin" - they should only coordinate between the view and the model.

## 2. Java/JSP Specific
- Avoid `<% Java code %>` blocks in JSP files.
- Use EL (Expression Language) and JSTL for dynamic content.

## 3. Web Components (Vanilla JS)
- Keep DOM manipulation logic separate from data fetching/processing logic.
