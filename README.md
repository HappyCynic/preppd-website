# Preppd

## Overview
This project is to maintain the Preppd webpage which provides a smart way to plan, pack, and prepare for your next trip. Whether you're heading out for a weekend or a month, Preppd personalizes packing lists based on your destination, weather, activities, and who’s traveling.

## Getting Started
To begin contributing to this project, follow the steps below:
1. **Clone the Repository**
   ```bash
   git clone https://github.com/your-username/preppd.git
   cd preppd
   ```
2. **Open in Visual Studio Code**
   Make sure you have [Visual Studio Code](https://code.visualstudio.com/) installed, along with the **Remote - Containers** extension to work with the configuration.
3. **Open the Development Container**
   - From the Command Palette (Ctrl + Shift + P), select **Remote-Containers: Reopen in Container**.
   - This will set up your development environment based on the configuration in the `.devcontainer` folder, ensuring you have the right tools and dependencies for the project.

## Editing the Code
- Use the standard coding practices and ensure you follow the project's contribution guidelines.
- When making changes, be sure to test thoroughly and follow any coding standards that may be in place.

## Running the Live Server
To run the project using a live server, use the following npm script:
```bash
npm run start
```
This command will start a live server and open your application in the default web browser. The server will automatically reload when changes are detected in the code. Run `npm ci` first to install the pinned dev server from `package-lock.json`. The dev server is [Vite](https://vite.dev) (Node 22.12 or later), configured in `vite.config.mjs` to serve the files exactly as they are, plus live reload; it is never used to build the site.

## Running the Tests
```bash
npm test
```
`tests/site.test.js` uses Node's built-in test runner. It serves a temporary copy of the site with the dev server and checks that every page loads, declares `lang="en"` and a viewport, that every local link and image path resolves and is served unchanged, that a missing page is a 404, and that live reload still fires on HTML and CSS changes. It needs no network access.

- All necessary tools are installed within a controlled environment.
- Any dependencies required for development are consistently available for all contributors.

### Key Files in `.devcontainer`:
- **devcontainer.json**: Defines the settings, extensions, and configurations needed for the development container.
- **Dockerfile**: Contains the commands to build the container with the required development environment.

## Contributing
We welcome contributions! Please adhere to the following steps:
- Fork the repository.
- Create a new branch.
- Commit your changes.
- Push your branch and create a pull request.

## License
This project is licensed under the Apache 2.0 License. See the [LICENSE](LICENSE) file for more details.

## Contact
For further inquiries or suggestions, please reach out to the maintainers via GitHub.
- Any dependencies required for development are consistently available for all contributors.

### Key Files in `.devcontainer`:
- **devcontainer.json**: Defines the settings, extensions, and configurations needed for the development container.
- **Dockerfile**: Contains the commands to build the container with the required development environment.

## Contributing
We welcome contributions! Please adhere to the following steps:
- Fork the repository.
- Create a new branch.
- Commit your changes.
- Push your branch and create a pull request.

## License
This project is licensed under the Apache 2.0 License. See the [LICENSE](LICENSE) file for more details.

## Contact
For further inquiries or suggestions, please reach out to the maintainers via GitHub.