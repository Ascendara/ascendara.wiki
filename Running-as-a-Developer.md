> The Ascendara API requires a key which is private as of now. Game browsing will not function properly. In `Browsing.jsx` replace the link "https://api.ascendara.app/json/games" with "https://api.ascendara.app/developer/json/games" for a preview game in order to make changes to the UI.
# Download the Source Files

1. Clone the repository
    ```sh
    git clone https://github.com/tagoWorks/ascendara.git
    ```

2. Install requirements
    ```sh
    npm install -r
    ```
# Run Live Developer Preview (Vite)
1. Open the directory in VSCode or use command prompt
2. Run the start script to concurrently run electron and vite
    ```sh
    npm run start
    ```

# Building Ascendara
1. Build the React app
    ```sh
    npm run build
    ```
    This will build the app in `src` into a single index, css, and js file. Look in `src/dist` for the files.

2. In the dist, move the assets folder into the parent folder

3. In the index.html file of the built react app, you will see "assets/index.css", and "assets/index.js". Simply remove the "assets/" leaving just the file
   name in the source.

4. Move all files into the `build` directory

5. In the main.js, go towards the bottom and delete `mainWindow.loadURL('http://localhost:5173/')`, and uncomment `mainWindow.loadURL('file://' + path.join(__dirname, 'index.html'));` in order to run correctly

6. Build the Electron app
   ```sh
   npm run dist
   ```
# Developer Tools
If you open settings and click F5, a few developer tools will show. This is what they do:
* **Open local directory:** Opens the directory where the Ascendara files are
* **Delete timestamp File:** Deletes the file indicating you've ran Ascendara before (to show welcome modals)
* **Hide development warning modal:** Hide the developer warning modal when loading the page