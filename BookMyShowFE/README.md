# Showtime UI

A plain HTML, CSS and JavaScript frontend for the Spring Boot API in `../BookMyShowBE`.

## Run

1. Start the backend from the repository root:

   ```bash
   cd BookMyShowBE
   ./mvnw spring-boot:run    # Windows: .\mvnw.cmd spring-boot:run
   ```

2. Serve the `BookMyShowFE` folder with any static server:
   - **VS Code:** right-click `index.html` → **Open with Live Server** (needs the Live Server extension).
   - **IntelliJ IDEA:** open `index.html` and click a browser icon at the top right of the editor.

The UI expects the API at `http://localhost:8080/api/v1`.