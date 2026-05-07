# User Management UI Specification

## 1. Overview
This document outlines the user interface (UI) specifications, component behaviors, and functional requirements for the **User Management Screen**. It is intended to guide software developers in implementing the frontend logic and visual layout accurately based on the provided wireframes.

## 2. Initial Page State (On Load)
When the user navigates to the User Management screen, the following initial state should be established:
* **Data Fetching:** The system fetches and populates the User Data Table (Left Panel) with existing user records.
* **Default Filters:** The **"Hide Disabled User"** checkbox is **checked** by default. Consequently, the table should only display users where the `Enabled` status is `true`.
* **Form State:** The Right Panel displays an empty form with the title **"New User"**. All text inputs are cleared, the role dropdown is reset, and the "Enabled" checkbox is unchecked.
* **Action Buttons:** The **"Save User"** button must be disabled (inactive) until all required fields in the form are filled and validated.

## 3. Layout Structure
The screen is divided into two primary, responsive panels integrated with a global top toolbar:
1. **Top Toolbar:** Contains global actions (`+ New User`, `Hide Disabled User`, `Save User`).
2. **Left Panel (Data Grid):** A tabular view of user records for quick scanning and selection.
3. **Right Panel (Detail Form):** A dedicated form area for creating new users or viewing/editing selected user details.

---

## 4. UI Components & Behaviors

### 4.1. Global Actions & Toolbar
* **`+ New User` Button**
  * **Visuals:** Left-aligned, primary blue background with white text and a '+' icon.
  * **Behavior:** When clicked, it deselects any active row in the left panel, resets the Right Panel form to its initial empty state, sets the form title to "New User", and places the cursor focus on the "Username" field.
* **`Hide Disabled User` Checkbox**
  * **Visuals:** Left-aligned, located immediately next to the "+ New User" button.
  * **Behavior:** * **Checked (Default):** Applies a dynamic filter to the table to hide any user records where `Enabled = false`.
    * **Unchecked:** Removes the filter, displaying all user records regardless of their status.
* **`Save User` Button**
  * **Visuals:** Right-aligned, primary blue background with white text.
  * **Behavior:** Submits the form data to the backend API.
  * **Validation State:** Should remain inactive/disabled until all required fields (Username, Display Name, Email) pass frontend validation. Upon successful save, the data table should refresh to reflect the changes, and a success notification should appear.

### 4.2. Left Panel: User Data Table
A data grid displaying user records. It includes interactive headers for sorting and filtering.

**Columns:**
| Column Name | Data Type | UI/Interaction Features |
| :--- | :--- | :--- |
| **ID** | Integer | Displays Up/Down sort arrows and a Filter (funnel) icon. |
| **User Name** | String | Displays Up/Down sort arrows and a Filter (funnel) icon. |
| **Email** | String | Displays Up/Down sort arrows and a Filter (funnel) icon. |
| **Enabled** | Boolean | Displays `true` or `false`. Displays Up/Down sort arrows and a Filter (funnel) icon. |

**Row Behaviors:**
* **Hover State:** Rows should have a subtle background color change on mouse hover to indicate interactivity.
* **Selection State:** Clicking a row highlights it completely (e.g., light blue background, as demonstrated on the "Test User" row in the mockup).
* **Action on Click:** Selecting a row populates the Right Panel form with the selected user's specific data. The form title should dynamically change to reflect that an existing user is being edited (e.g., "Edit User").

### 4.3. Right Panel: User Entry Form
The form used for both data entry (creation) and modification (editing). 

**Form Fields:**
1. **Username**
   * Type: Text Input
   * Constraints: **Required**, Must be unique.
2. **Display Name**
   * Type: Text Input
   * Constraints: **Required**.
3. **Phone**
   * Type: Text Input
   * Constraints: Optional. Should accept standard phone number formats.
4. **Email**
   * Type: Text Input
   * Constraints: **Required**. Must pass standard email Regex validation.
5. **User Roles**
   * Type: Dropdown / Multi-select Input
   * Placeholder: `"Select user roles..."`
   * Options: **`Guest`**, **`Admin`**, **`SuperAdmin`**
   * Behavior: Clicking the input opens a dropdown menu. Selected items should be clearly highlighted (e.g., solid blue background for selected items like "Guest"). The component should support multiple selections if the system architecture permits multiple roles per user.
6. **Enabled**
   * Type: Checkbox
   * Default: Unchecked (when creating a new user).

---

## 5. Error Handling & Validation
* **Inline Validation:** If a user attempts to save or focus-leaves a required field (`blur` event) while it is empty, outline the field in red and display a subtle error message below it (e.g., "This field is required").
* **Email Validation:** Display an "Invalid email format" warning if the email input does not match a standard email pattern.
* **Duplicate Username:** Upon saving or field blur, verify if the Username already exists in the database. If it does, display an error: "Username already exists. Please choose another."

## 6. Non-Functional Requirements
* **Responsiveness:** On smaller screens (tablets/mobile), the layout must shift from a two-column grid to a single-column stacked layout in the following order: Top Toolbar -> Data Table -> User Form.
* **Accessibility (a11y):** All form inputs must have associated `<label>` tags. Action buttons must have clear `aria-labels`. The data table and form fields should be fully navigable via keyboard (Tab/Arrow keys) for visually impaired users or power users.
