![Screenshot](https://github.com/user-attachments/assets/4e56112d-8282-449c-a180-d55a478d61e8)
# Book Database (Tkinter Desktop Viewer)

A lightweight desktop GUI application built in **Python** using **Tkinter** and **Pillow (`PIL`)** to browse book records—displaying cover artwork alongside book title, author, and price details.

## Features
- **Object-Oriented Book Model:** Encapsulates book metadata (`title`, `author`, `price`) and cover image references within a `Book` class.
- **Cover Artwork & Metadata Display:** Renders book cover images via Pillow (`Image` / `ImageTk`) and updates title, author, and price labels dynamically.
- **Navigation Controls:** Includes forward (`>>`), back (`<<`), and exit controls to step through the book catalog.

## Tech Stack & Dependencies
- **Language:** Python 3
- **GUI Toolkit:** Tkinter (standard library)
- **Image Processing:** Pillow (`PIL`)

## Project Structure & Assets
The script expects the following files in the project working directory (or updated paths in the code):
- Python application script (e.g., `book_database.py`)
- Book cover image files (`homeland_rasalvatore2.png`, `exile_rasalvatore2.png`, `sojurn_rasalvatore2.png`, `thecrystalshard_rasalvatore2.png`, `streamsofsilver_rasalvatore2.png`)
- Optional window icon (`Book_Databases_Icon.ico`)

## Getting Started
1. Install Pillow if it is not already installed:
   ```bash
   pip install pillow
   ```
2. Place your cover image files (and optional `.ico` file) alongside the Python script.
3. Run the application:
   ```bash
   python book_database.py
   ```

## Planned Improvements
- Fix edge-case button state handling and widget reuse so navigation stays locked cleanly to the first and last entries.
- Back the catalog with a SQLite or SQL database instead of hardcoded entries, and add search/filtering or record-editing features.

## Author
- Roland Richardson
- GitHub: https://github.com/RolandRichardson2009
- LinkedIn: https://www.linkedin.com/in/roland-richardson/
