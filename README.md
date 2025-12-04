
# 🐾 Premium Dog Food Landing Page

A pixel-perfect, fully responsive marketing landing page for a premium dog food brand. This project demonstrates modern **HTML5** and **CSS3** techniques, focusing on semantic structure, CSS Grid/Flexbox layouts, and clean typography.

---

## 📖 Table of Contents
1. [Getting Started](#-getting-started)
2. [Project Structure](#-project-structure)
3. [Architecture & Code Explanation](#-architecture--code-explanation)
4. [How to Edit the Code](#-how-to-edit-the-code)
5. [Technologies Used](#-technologies-used)

---

## 🚀 Getting Started

Follow these instructions to get a copy of the project up and running on your local machine.

### Prerequisites
*   A code editor (Recommended: [VS Code](https://code.visualstudio.com/))
*   A web browser (Chrome, Firefox, Safari, etc.)
*   **Git** installed on your machine (optional, if you want to clone).

### Option A: Clone the Repository (Recommended)
Open your terminal (Command Prompt or Terminal) and run the following commands:

```bash
# 1. Clone the repository
git clone https://github.com/xwaynex/gemCommerce.git

# 2. Navigate into the project folder
cd gemCommerce
```

### Option B: Download Manually
1.  Click the **Code** button at the top right of this page.
2.  Select **Download ZIP**.
3.  Extract the ZIP file to a folder on your computer.

### How to Run
1.  Navigate to the project folder.
2.  Locate the `index.html` file.
3.  **Double-click** `index.html` to open it in your default web browser.
4.  *Tip for VS Code users:* Install the "Live Server" extension, right-click `index.html`, and select "Open with Live Server" for automatic updates as you edit.

---

## 📂 Project Structure

This project uses a standard, simple file architecture suitable for static websites.

```text
gemCommerce/
│
├── index.html      # The skeleton: Structure, text, and content
├── style.css       # The skin: Colors, layout, fonts, and responsiveness
└── README.md       # Documentation (You are reading this)
```

---

## 🏗 Architecture & Code Explanation

This project is built without frameworks (like React or Bootstrap) to ensure lightweight performance and cleaner code. Here is how the logic works:

### 1. HTML5 (Semantic Structure)
The `index.html` file uses **Semantic Tags**. This helps search engines (SEO) and screen readers understand the content.
*   **`<header>` / `.hero-section`**: The top area with the main hook and call-to-action.
*   **`<section>`**: Each distinct part of the page (Stats, Gastrointestinal Health, Prebiotics) is wrapped in its own section tag.
*   **SVG Icons**: Icons are embedded directly in the HTML code (inline SVG) so they load instantly without external requests.

### 2. CSS3 (The Styling Logic)

#### **Global Variables (`:root`)**
We use CSS variables at the top of `style.css`. This acts as a "Config" for the design. If you want to change the brand color, you only change it in one place.
```css
:root {
    --primary-cta: #E96650;  /* The orange button color */
    --bg-light-gray: #F8F8F8; /* The section background */
    --font-main: 'Inter', sans-serif;
}
```

#### **The Layout System (CSS Grid)**
The website relies heavily on **CSS Grid** to create the two-column layouts.
*   **`.grid-2-col`**: This class creates a split layout (50% left, 50% right).
*   **Equal Height Logic**: By default, CSS Grid stretches children to match the height of the tallest element. This ensures that if the text is long, the image next to it stretches to match that height, and vice versa.

#### **Responsiveness (Mobile Adaptability)**
At the bottom of `style.css`, you will find **Media Queries** (`@media`).
*   **Desktop First**: The default styles are for large screens.
*   **Tablet (`max-width: 992px`)**: Adjusts font sizes and padding.
*   **Mobile (`max-width: 768px`)**:
    *   Changes `grid-template-columns` from 2 columns to 1 column.
    *   Stacks images and text vertically.
    *   Adjusts button widths to be full-screen.

---

## ✏️ How to Edit the Code

### 1. Changing Colors
To change the main button color (Orange) to Blue:
1.  Open `style.css`.
2.  Find the `:root` section at the very top.
3.  Change `--primary-cta: #E96650;` to `--primary-cta: #0000FF;`.
4.  Save and refresh your browser.

### 2. Changing Text
To update the headlines or paragraph text:
1.  Open `index.html`.
2.  Use `Ctrl+F` (Windows) or `Cmd+F` (Mac) to search for the text you want to change (e.g., "Real Food").
3.  Type your new text between the tags (e.g., `<h3>New Text Here</h3>`).
4.  Save and refresh.

### 3. Swapping Images
1.  Find an image URL you want to use (or put an image file in your folder).
2.  In `index.html`, look for the `<img>` tags.
3.  Change the source attribute:
    ```html
    <!-- Change this -->
    <img src="old-image-url.jpg" ...>
    
    <!-- To this -->
    <img src="my-new-dog.jpg" ...>
    ```

---

## 🛠 Technologies Used
*   **HTML5**: Semantic markup.
*   **CSS3**: Custom properties, Flexbox, CSS Grid.
*   **Google Fonts**: 'Inter' font family.
*   **Unsplash**: Placeholder photography.

---

**Happy Coding!** 🐶