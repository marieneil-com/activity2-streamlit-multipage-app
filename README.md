# Marie Neil Streamlit Multipage Portfolio

A personal multipage portfolio app built with Streamlit.

## Overview

This project is a Streamlit app with a custom UI layer defined in `ui.py` and page modules under `pages/`.

Current pages and content:
- `Home.py`: Hero section, focus metric, interest cards, and an app exploration selector.
- `pages/2_About.py`: About section, personal info cards, interests multiselect, and journey tabs (Education, Focus, Goals).
- `pages/3_Skills.py`: Core strengths and growth traits chips, self-assessment skill bars, and daily balance suggestions.
- `pages/4_Projects.py`: Project list with category filter, search, external link button, and a simple project poll.
- `pages/5_Contact.py`: Contact information and social profile links.

## Tech Stack

- Python
- Streamlit
- Custom HTML/CSS/JS injected through Streamlit components

## UI Architecture (`ui.py`)

`ui.py` centralizes shared presentation logic and reusable components:
- Global style injection (`set_page_style`) with custom color palette, fonts, layout styling, and component theming.
- Inline SVG icon registry (`ICONS`) and helper (`get_icon`).
- Reusable UI builders:
  - `render_topbar`
  - `render_typing_hero`
  - `render_section_header`
  - `render_glass_card`
  - `render_interest_card_html`
  - `render_skill_bar`
  - `render_info_card`
  - `render_divider`
- Scroll reveal behavior via injected JavaScript IntersectionObserver.

## Project Structure

```text
.
|-- Home.py
|-- ui.py
|-- pages/
|   |-- 2_About.py
|   |-- 3_Skills.py
|   |-- 4_Projects.py
|   `-- 5_Contact.py
|-- README.md
`-- .gitignore
```

## Local Setup

1. Create and activate a virtual environment (recommended).
2. Install Streamlit:

```bash
pip install streamlit
```

3. Run the app:

```bash
streamlit run Home.py
```

The app should open at `http://localhost:8501`.

## Notes

- This repository currently does not include a `requirements.txt` file.
- The theme mode is currently fixed to `"Night Rose"` in `render_theme_controls()`.
