# Install the prerequisites onto your computer
In order to run Ascendara from source, there are a couple of different programs you need to have installed on your computer:
* Node.js - Required for npm and the JavaScript runtime
    * Version 18 or higher recommended
* Python - Required for build scripts
    * Python 3.x (the build process uses execute.py)
* Windows Build Tools - Since this is a Windows application
    * Visual Studio Build Tools with Windows SDK
    * This is needed for native dependencies like diskusage and electron-related builds
* Git - For cloning the repository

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
2. In the `build/main.js` file, change isDev to equal true
3. Run the start script to concurrently run electron and Vite
    ```sh
    npm run start
    ```

# Build Ascendara from source to EXE
1. Run the distribution command
    ```sh
    npm run dist
    ```
    This will build the app using the `execute.py` file, which will build the react app then the electron app.

2. View your files in the `dist/` directory


# Building Ascendara Manually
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
   npm run buildwithelectron
   ```