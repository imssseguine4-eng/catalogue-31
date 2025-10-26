# The Catalogue Savvy Blog

This repository contains the static HTML and CSS files for "The Catalogue Savvy," an inspirational companion blog for the main `cataloguethisweek.com` website. The site is designed to share motivational stories about how smart, strategic shopping can empower individuals and families to achieve their dreams, built entirely without JavaScript.

## Project Overview

The blog's purpose is to frame the act of saving money not as a sacrifice, but as a positive and empowering step toward personal goals. It features uplifting stories that connect the practical use of weekly flyers to the achievement of life's bigger ambitions. It supports the main `cataloguethisweek.com` platform by providing emotionally resonant content that inspires and motivates users.

### Design & Tone Choices

Based on the project's random selection requirements, the following identity was established for this version of the blog:

*   **Language:** French (Canada)
*   **Theme:** Inspirational / Motivational (Utilizing a warm, soft, and uplifting color palette of soft peach, cream, and gentle teal).
*   **Font:** Pacifico (A friendly, cursive display font from Google Fonts, chosen for its warm and encouraging feel).
*   **Tone of Voice:** Inspirational / Motivational

This results in a blog with a gentle, positive, and encouraging aesthetic that positions smart shopping as a tool for personal fulfillment.

### Technical Specifications

*   **Frameworks:** None. This is a pure HTML5 and CSS3 static website.
*   **Styling:** A single `styles.css` file manages all styling, including the inspirational theme, responsive layouts, and typography.
*   **Responsiveness:** The layout is mobile-first, using CSS Flexbox and Grid for a seamless experience on all screen sizes.
*   **Dependencies:** The only external resources are the "Pacifico" and "Lato" fonts fetched from Google Fonts.

## File Structure

The project uses a simple, flat structure for easy management.

```
/
├── index.html                  # Homepage - Features the latest inspirational stories
├── offers.html                 # A directory of flyers, framed as opportunities
├── about.html                  # About Us page explaining our mission to inspire
├── contact.html                # A page to encourage readers to share their stories
├── styles.css                  # All CSS styles for the website
├── article-woolworths-au.html  # Story of well-being through fresh food (AU)
├── article-costco-ca.html      # Story of investing in the future with bulk buys (CA)
├── article-kaufland-de.html    # Story of sparking creativity in the kitchen (DE)
├── article-sainsburys-uk.html  # Story of enhancing quality of life (UK)
├── article-shoprite-us.html    # Story of financial empowerment (US)
├── article-shoprite-za.html    # Story of saving for big dreams (ZA)
└── README.md                   # This documentation file
```

### How to Add a New Article

Adding a new inspirational story is straightforward:

1.  **Create a New File:** Create a new HTML file in the root directory (e.g., `article-new-story.html`).
2.  **Use a Template:** Copy the entire content from an existing article file (like `article-costco-ca.html`) and paste it into your new file.
3.  **Update Head Content:** In the `<head>` section, update the `<title>` and `<meta>` description/keywords tags in French to reflect the new story's topic.
4.  **Update Article Header:** Change the `<h1>` to the new story's title. Update the publish date and category.
5.  **Write New Content:** Replace the sample text within the `<div class="article-content">` with your new 600-word inspirational story, maintaining the motivational tone in Canadian French.
6.  **Update Sidebars:** Update the "Histoires Inspirantes" list in your new article's sidebar. It is also best practice to add a link to your new story in the sidebars of the *other* existing articles.
7.  **Add to Homepage:** Open `index.html` and add a new `<article class="article-card">` block in the "Histoires Récentes" section. Update the link, title, and excerpt to point to your new article file.
