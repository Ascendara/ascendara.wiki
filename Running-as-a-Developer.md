> The Ascendara API is private for now. Please contact tago if you're trying to contribute in order to obtain the key. For now, game browsing will not function properly. In `Browsing.jsx` replace the API fetch link "https://api.ascendara.app/json/games" with "https://api.ascendara.app/developer/json/games" and remove any fetches for "getToken" or "token" in the code, and any headers that are attached to API fetches. Or you can use the developer browsing component in the [`readme`](https://github.com/tagoWorks/ascendara/blob/main/readme/Browsing%20-%205.8.5.jsx) source directory with this process already completed. This will give you fake games for UI development.

# Download the Source Files
1. Clone the repository
    ```sh
    git clone https://github.com/tagoWorks/ascendara.git
    ```

2. Install requirements
    ```sh
    npm install -r
    ```
3. Replace the browsing page, `src/browsing.jsx`, with the developer browsing page template found in the repository at `readme/Browsing - 0.0.0.jsx`
   

# Run Live Developer Preview (Vite)
1. Open the directory in VSCode or use command prompt
2. Run the start script to concurrently run electron and Vite
    ```sh
    npm run start
    ```

# Building Ascendara
1. Build the React app
    ```sh
    npm run build
    ```
    This will build the app in `src` into a single index, css, and js file. Look in `src/dist` for the files.

2. In `src/dist`, move the 2 files in the 'assets' directory into the parent directory, along with the index.

3. In index.html file of the built react app, you will see "assets/index-########.css", and "assets/index-########.js". Simply remove the "assets/" in both areas, leaving just the file name. "########" being a random string of characters and numbers.

4. Move all files in `src/dist` into the `build` directory, along with the preload.js and main.js

5. In the main.js, go towards the bottom to delete `mainWindow.loadURL('http://localhost:5173/')`, and uncomment `mainWindow.loadURL('file://' + path.join(__dirname, 'index.html'));` in order for the app to run correctly when built

6. Build the Electron app
   ```sh
   npm run dist
   ```

# Developer Tools
If you open settings and click F5, a few developer tools will show. This is what they do:
* **Open local directory:** Opens the directory where the Ascendara files are
* **Delete timestamp File:** Deletes the file indicating you've ran Ascendara before (to show welcome modals)
* **Hide development warning modal:** Hide the developer warning modal when loading the page