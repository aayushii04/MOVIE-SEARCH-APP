NAME-AAYUSHI SANWAL
PORJECT NAME-MOVIE SEARCH APP
DESCRIPTION# 🎬 Movie Search Application

## 📝 Project Description

This project is a single-page **Movie Search Application** that allows users to search for movies and instantly view detailed information about them. It serves as a practical demonstration of integrating external data into a dynamic web interface.

The application leverages the **[INSERT ACTUAL API NAME HERE, e.g., The Movie Database (TMDb)]** to fetch real-time movie data, including:

* **Title**
* **Release Date** and **Year**
* **Plot Summary**
* **Poster Image**
* **Genre, Director, and Cast**

### Core Skills Demonstrated:

* **REST API Interaction:** Using the `fetch()` API to make asynchronous requests.
* **JSON Data Handling:** Processing and structuring the data received from the API.
* **Dynamic DOM Manipulation:** Generating and updating the search results and movie details based on user input.
* **Event Handling:** Capturing user actions, such as form submissions and button clicks.

---

## 🚀 How to Run the Project

Since all the project code (HTML, CSS, and JavaScript) is bundled into a single file, setup is quick and easy.

### 1. Prerequisites (Crucial Step!)

You must have an **API Key** from the movie database service you are using.

1.  Visit the official website of the API you used (e.g., [TMDb website](https://www.themoviedb.org/documentation/api) or **[INSERT API WEBSITE LINK HERE]**) and register for a key.
2.  Open your project file (e.g., `index.html`) and locate where the API key is used in the JavaScript code.
3.  **Insert your personal API key** into the code where indicated. **The application will not function without a valid key.**

### 2. Execution

1.  **Save the File:** Ensure all your code is saved in a single file (e.g., `index.html`).
2.  **Open in Browser:** Navigate to the file on your local machine.
3.  **Double-Click:** Double-click the file to open it automatically in your web browser (Chrome, Firefox, etc.).

The application will launch, ready for you to start searching!

---

## ✨ Optional/Bonus Features Implemented

*(Use this section to highlight features you added beyond the basic requirements)*

* **Debouncing Search Input:** Implemented a delay on the search field to prevent excessive API calls while the user is typing, improving performance and avoiding API limits.
* **Local Storage History:** The application saves the user's last 5 search queries to **local storage** and displays them as clickable suggestions.
* **Detailed Modal View:** When a user clicks on a search result, a detailed modal window appears instead of replacing the main content, providing a cleaner user experience.
* **Error Handling:** Implemented robust checks for network issues, failed API responses, and "Movie not found" errors, displaying clear, user-friendly messages.
