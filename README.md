# Product Sales Dashboard

A simple, responsive single-page web application built with vanilla HTML, CSS, and JavaScript, leveraging Bootstrap for styling. This application displays a list of products with their individual and overall total sales.

## Features

*   **Product Sales Table:** Displays a table (`#product-sales`) listing various products, their quantities sold, price per unit, and calculated total sales for each product.
*   **Dynamic Total Sales:** Automatically calculates and displays the overall total sales (`#total-sales`) for all products, updating accurately after rendering.
*   **Responsive Design:** Utilizes Bootstrap to ensure the layout is professional and adapts well to different screen sizes.
*   **Vanilla JavaScript:** All functionality is implemented using client-side vanilla JavaScript, requiring no backend server.
*   **Loading & Error States:** Includes basic loading and error handling messages for a better user experience.
*   **CDN-based Libraries:** Bootstrap is loaded via CDN, ensuring no build tools are required.

## Technologies Used

*   **HTML5:** For the page structure.
*   **CSS3:** For custom styling.
*   **JavaScript (ES6+):** For all dynamic functionality.
*   **Bootstrap 5.3:** For responsive design, pre-built components (table, alerts), and overall professional look and feel.

## Setup and Usage

This is a single-page application, so setup is straightforward:

1.  **Clone the repository (or download `index.html`, `README.md`, `LICENSE`):**
    ```bash
    git clone https://github.com/your-username/product-sales-dashboard.git
    cd product-sales-dashboard
    ```
    *(Note: Replace `your-username` with the actual repository if this were a real GitHub project.)*

2.  **Open `index.html`:**
    Simply open the `index.html` file in your web browser. All content and functionality are self-contained within this file and its linked CDNs.

The application will load the product sales data (currently hardcoded in JavaScript for demonstration) and display the table and total sales.

## Project Structure

*   `index.html`: The main HTML file containing the structure, embedded CSS, and embedded JavaScript.
*   `README.md`: This documentation file.
*   `LICENSE`: The MIT License for the project.

## Code Explanation

The JavaScript code within `index.html` performs the following key tasks:

1.  **`productData` Array:** A hardcoded array of objects represents the product sales data. Each object contains `id`, `name`, `quantity`, and `price`.
2.  **`DOMContentLoaded` Listener:** Ensures that the JavaScript code runs only after the entire HTML document has been fully loaded and parsed.
3.  **`showError()` and `hideMessages()`:** Functions to manage the display of loading and error alert messages.
4.  **`renderProductSalesTable(data)`:**
    *   Retrieves the `<tbody>` element of the `#product-sales` table.
    *   Clears any existing rows.
    *   Iterates through the `productData` array.
    *   For each product, it calculates the `totalProductSales` (`quantity * price`).
    *   Creates a new table row (`<tr>`) and populates it with `<td>` elements for product details and its total sales, then appends it to the `<tbody>`.
    *   Calls `updateTotalSales()` to refresh the overall total.
5.  **`updateTotalSales(total)`:**
    *   Locates the `<span>` element with the ID `total-sales`.
    *   Updates its `textContent` to display the formatted overall total sales.
6.  **Loading Simulation:** A `setTimeout` is used to simulate network latency, demonstrating the loading state before the data is rendered.

## License

This project is open-sourced under the MIT License. See the `LICENSE` file for more details.