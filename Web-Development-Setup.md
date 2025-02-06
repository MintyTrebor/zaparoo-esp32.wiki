_This page is only applies to developers looking to modifiy the web ui._

The web ui is a [Svelte](https://svelte.dev/) project. The ui is compiled and minified to a single using [Vite](https://vite.dev/).

## Required Software
1. NodeJs (currently 22.13.x)
2. Visual Studio Code

## Setup Instructions
1. Open the "svelte-esp32" in visual studio code.
2. Open a new powershell terminal (Under the "Terminal" menu option).
3. Run the command "npm install"
4. Run the command "npm run setup" (adds additional config files)


## How To Develop 
You will need an ip address of a previously setup and running esp32. Once you have that device the setup, edit the VITE_ESP_IP variable to match the ip address. After saving the file, you can use the command "npm run dev" to start a proxy server to the backend. Any changes down to the project files will automatically .