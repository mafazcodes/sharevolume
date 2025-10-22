# SEC Entity Common Stock Shares Outstanding Viewer

This project provides a simple, responsive web application to view the historical common stock shares outstanding for a given company, fetched directly from the U.S. Securities and Exchange Commission (SEC) EDGAR API. The application highlights the maximum and minimum shares outstanding values reported after 2020.

## Features

*   **Dynamic Data Fetching:** Retrieve real-time data from the SEC EDGAR API.
*   **Company-Specific View:** Display entity name, maximum, and minimum shares outstanding with their respective fiscal years.
*   **Interactive CIK Input:** Easily switch between different companies by providing their Central Index Key (CIK) in the URL.
*   **Responsive Design:** Built with Tailwind CSS for a mobile-first and adaptive user experience.
*   **CORS Proxy Integration:** Utilizes a CORS proxy (e.g., AIPipe/AllOrigins) to overcome cross-origin restrictions when fetching data from the SEC API in a browser environment.

## Getting Started

### Prerequisites

You need a web browser to open the `index.html` file. No server-side setup is required to run the client-side application.

### Installation

1.  Save the `index.html`, `README.md`, and `LICENSE` files into a single directory.
2.  Ensure the `uid.txt` file is also present in the same directory (as it's part of the project assets, though not directly used in the HTML).

### Usage

1.  Open `index.html` in your web browser. By default, it will display data for **Carrier Global (CIK: 0001783180)**.
2.  To view data for a different company, append `?CIK=XXXXXXXXXX` to the URL in your browser's address bar, replacing `XXXXXXXXXX` with the 10-digit CIK of the desired company. The page will dynamically update without a full reload.

    **Example:**
    To view data for Apple Inc. (CIK: 0000320193), navigate to:
    `file:///path/to/your/project/index.html?CIK=0000320193`
    (Adjust the file path as necessary for your local setup.)

## Project Structure

*   `index.html`: The main web application file, containing HTML, Tailwind CSS, and JavaScript logic.
*   `README.md`: This file.
*   `LICENSE`: The MIT License for the project.
*   `uid.txt`: An attachment provided with the project.

## Technologies Used

*   **HTML5:** Structure of the web page.
*   **Tailwind CSS:** For styling and responsive design.
*   **JavaScript (ES6+):** For data fetching, processing, and dynamic updates.
*   **SEC EDGAR API:** Source of financial data.
*   **AIPipe (AllOrigins):** Used as a CORS proxy.

## License

This project is licensed under the MIT License - see the `LICENSE` file for details.