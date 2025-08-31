# beware-modern-cv

A [Typst](https://typst.app/) CV template, inspired by [moderncv](https://github.com/moderncv/moderncv).

This template is a modification of the excellent [moderner-cv](https://typst.app/universe/package/moderner-cv) and is designed to be a starting point for creating your own personalized and authentic CV.

![Vasiliy Kaylo's CV](assets/example.png)

## Why Use This Template?

The job market can often feel like you're trying to fit into a predefined box. This template is for those who want to break out of that box.

-   **Be Authentic:** Don't just list your skills; tell your story. This template is designed to be adapted, tweaked, and personalized to reflect who you are.
-   **Meaningful Conversations:** A CV that reflects your personality and passions can lead to more engaging and meaningful interview discussions.
-   **A Good Fit:** Presenting yourself authentically helps you and the employer determine if the role is a good fit for you.

## Prerequisites

Before you begin, ensure you have the following installed:

-   [**Typst**](https://github.com/typst/typst#installation): The typesetting system used by this template.
-   [**Pixi**](https://pixi.sh/latest/#installation): A cross-platform package manager, used for a consistent development environment.

## Getting Started

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/pavelzw/beware-modern-cv.git
    cd beware-modern-cv
    ```

2.  **Install dependencies:**
    This project uses `pixi` to manage dependencies. To install them, run:
    ```bash
    pixi install
    ```
    This will also install the necessary fonts, including FontAwesome for icons.

3.  **Start the development server:**
    To see your CV and have it automatically recompile on changes, run:
    ```bash
    pixi run watch
    ```
    This will create a `template/example.pdf` file with the example CV.

4.  **Customize your CV:**
    Open `template/example.typ` and start editing. The next section explains the different parts of the template you can use.

## Usage

The main entry point is the `#show` rule, where you configure your personal details.

```typst
#import "@local/beware-modern:0.1.0": *

#show: beware-modern-cv.with(
  name: "Vasiliy Kondrat'yevich Kaylo",
  subtitle: "Welder",
  lang: "en",
  social: (
    email: "kaylo@example.com",
    github: "your-github",
    linkedin: "your-linkedin",
    web: "your-website.com",
    phone: "+123456789",
  ),
)
```

### Template Functions

Here are the functions you can use to build your CV:

-   `#intro([...])`: A short introductory text about yourself.
-   `#education(...)`: Showcase your degrees.
-   `#cv-category-grid((...))`: A grid to display your skills, grouped by category.
-   `#cv-career-experience(...)`: Detail your work experience, passions, and achievements.
-   `#cv-repo(...)`: Highlight a specific GitHub repository.
-   `#cv-talk(...)`: List any conference talks you've given.
-   `#cv-small-category-list((...))`: A more compact list for skills or other categorized items.
-   `#cv-small-entry-with-date(...)`: A generic entry with a date, useful for publications or other time-based achievements.

For detailed examples of how to use these, please refer to the `template/example.typ` file.

## Local Development and Customization

This template is meant to be a starting point. You are encouraged to modify it to your liking.

### Local Package Setup

To use this template as a local package for other `typst` projects on your system, you can link it. This allows you to import it using `#import "@local/beware-modern:0.1.0": *`.

**Linux:**
```bash
# linux
mkdir -p ~/.local/share/typst/packages/preview/beware-modern-cv
ln -s $(pwd) ~/.local/share/typst/packages/preview/beware-modern-cv/0.1.0
```

**macOS:**
```bash
# macos
mkdir -p ~/Library/Application\ Support/typst/packages/preview/beware-modern-cv
ln -s $(pwd) ~/Library/Application\ Support/typst/packages/preview/beware-modern-cv/0.1.0
```

### A Note on Fonts

This template uses the [FontAwesome](https://fontawesome.com/) icon set. If you use the `pixi`-based setup, the fonts are automatically handled for you. If you want to use this template without `pixi`, you will need to install FontAwesome on your system or configure `typst` to use the font files via the `--font-path` argument.

## Acknowledgements

-   The name of this template pays homage to the TV shows "Ostorozhno Modern" and "Polny Modern".
-   The character Kaylo was chosen for the example PDF, reflecting a shared experience of growing up in Leningrad Oblast.
