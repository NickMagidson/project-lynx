<a id="readme-top"></a>

<!-- PROJECT LOGO -->
<br />
<div align="center">
  <a href="https://github.com/NickMagidson/project-lynx">
    <img src="./brand-kit/lynx-logo-clear.png" alt="Logo" height="140">
  </a>

<h3 align="center">Project: Lynx</h3>

  <p align="center">
    A realtime satellite tracker built in TypeScript and Cesium.
    <br />
    <!-- <a href="https://github.com/NickMagidson/project-lynx"><strong>Explore the docs »</strong></a> -->
    <!-- <br /> -->
    <!-- <br /> -->
    <a href="https://lynxspace.onrender.com">View Demo</a>
    &middot;
    <a href="https://github.com/NickMagidson/project-lynx/issues/new?labels=bug">Report Bug</a>
    &middot;
    <a href="https://github.com/NickMagidson/project-lynx/issues/new?labels=enhancement">Request Feature</a>
  </p>
</div>



<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>



<!-- ABOUT THE PROJECT -->
## About The Project

[![Lynx Screenshot][product-screenshot]](https://lynxspace.onrender.com)

Welcome! Lynx is an application that tracks objects in Earth's orbit. Everything from debris to commercial satellites.

With an Express API, we ingest the orbital data in the OMM format and calculate the satellite positions with SGP4. From there, we serve to our React view. Making it a searchable satellite catalog on an interactive 3D globe.

This has been one of those projects that has gone through many iterations over the past few years.

<p align="right">(<a href="#readme-top">back to top</a>)</p>



### Built With

* [![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
* [![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/) 
* [![TanStack Start](https://img.shields.io/badge/TanStack_Start-FF4154?style=for-the-badge&logo=tanstack&logoColor=white)](https://tanstack.com/start)
* [![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
* [![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
* [![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
* [![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)](https://www.prisma.io/) 
* [![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
* [![CesiumJS](https://img.shields.io/badge/CesiumJS-6CADDF?style=for-the-badge&logo=cesium&logoColor=white)](https://cesium.com/platform/cesiumjs/) 
* [![satellite.js](https://img.shields.io/badge/satellite.js-1B365D?style=for-the-badge&logo=github&logoColor=white)](https://github.com/shashwatak/satellite-js)

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- GETTING STARTED -->
## Getting Started

There are two ways to start this app. The quick way which gives you a sample data set for basic testing and building features with less performance friction. And the full way, by running all Docker containers. Allowing full satellite catalogs of 30,000+ entities, db migrations, additonal services, etc.

<!-- ### Prerequisites

This is an example of how to list things you need to use the software and how to install them.
* npm
  ```sh
  npm install npm@latest -g
  ``` -->

### Quickstart
Starts the app with 200 sample OMMs.
```sh
git clone https://github.com/NickMagidson/project-lynx.git
cd project-lynx
npm install
npm run dev
```
You should be good to go after this!

### Docker

1. Make sure you have Docker installed and the daemon is running. Clone the repository and enter its directory:
    ```sh
    git clone https://github.com/NickMagidson/project-lynx.git
    cd project-lynx
    ```

2. The defaults work without an `.env` file. To change ports, database credentials, the API URL, or the Cesium ion token, copy the example file and edit it:
    ```sh
    cp .env.example .env
    ```

3. Start the development stack:
    ```sh
    make dev
    ```

This builds the development images, starts PostgreSQL, runs database migrations, and starts the API and Vite frontend. It then follows the container logs. Docker installs the app dependencies in the containers, so you do not need to run `npm install` on your computer.

* Open the frontend at [http://localhost:5173](http://localhost:5173). 
* The API runs at [http://localhost:3000](http://localhost:3000).
* Check [http://localhost:3000/health](http://localhost:3000/health) to confirm it is responding. 

The sample OMM file supplies the initial satellite data. 

Set `VITE_CESIUM_ION_ACCESS_TOKEN` in `.env` to get the Cesium globe working.

To view the SQL data via Prisma:
```sh
make studio
```


When your finished. Press `Ctrl+C` to stop following the logs. To stop the containers, run:

```sh
make down
```

PostgreSQL data remains in a Docker volume after `make down`.

<!-- ### Installation

1. Get a free API Key at [https://example.com](https://example.com)
2. Clone the repo
   ```sh
   git clone https://github.com/NickMagidson/project-lynx.git
   ```
3. Install NPM packages
   ```sh
   npm install
   ```
4. Enter your API in `config.js`
   ```js
   const API_KEY = 'ENTER YOUR API';
   ```
5. Change git remote url to avoid accidental pushes to base project
   ```sh
   git remote set-url origin https://github.com/NickMagidson/project-lynx.git
   git remote -v # confirm the changes
   ``` -->

<p align="right">(<a href="#readme-top">back to top</a>)</p>



<!-- USAGE EXAMPLES -->
<!-- ## Usage

Use this space to show useful examples of how a project can be used. Additional screenshots, code examples and demos work well in this space. You may also link to more resources.

_For more examples, please refer to the [Documentation](https://example.com)_

<p align="right">(<a href="#readme-top">back to top</a>)</p>
 -->


<!-- ROADMAP -->
<!-- ## Roadmap

- [ ] Feature 1
- [ ] Feature 2
- [ ] Feature 3
    - [ ] Nested Feature

See the [open issues](https://github.com/NickMagidson/project-lynx/issues) for a full list of proposed features (and known issues).

<p align="right">(<a href="#readme-top">back to top</a>)</p> -->



<!-- CONTRIBUTING -->
<!-- ## Contributing

Contributions are what make the open source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

If you have a suggestion that would make this better, please fork the repo and create a pull request. You can also simply open an issue with the tag "enhancement".
Don't forget to give the project a star! Thanks again!

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Top contributors:

<a href="https://github.com/NickMagidson/project-lynx/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=NickMagidson/project-lynx" alt="contrib.rocks image" />
</a> -->



<!-- LICENSE -->
<!-- ## License

Distributed under the project_license. See `LICENSE.txt` for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p> -->



<!-- CONTACT -->
<!-- ## Contact

Your Name - [@twitter_handle](https://twitter.com/twitter_handle) - email@email_client.com

Project Link: [https://github.com/NickMagidson/project-lynx](https://github.com/NickMagidson/project-lynx)

<p align="right">(<a href="#readme-top">back to top</a>)</p> -->



<!-- ACKNOWLEDGMENTS -->
<!-- ## Acknowledgments

* []()
* []()
* []()

<p align="right">(<a href="#readme-top">back to top</a>)</p> -->



<!-- MARKDOWN LINKS & IMAGES -->
<!-- https://www.markdownguide.org/basic-syntax/#reference-style-links -->
[contributors-shield]: https://img.shields.io/github/contributors/NickMagidson/project-lynx.svg?style=for-the-badge
[contributors-url]: https://github.com/NickMagidson/project-lynx/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/NickMagidson/project-lynx.svg?style=for-the-badge
[forks-url]: https://github.com/NickMagidson/project-lynx/network/members
[stars-shield]: https://img.shields.io/github/stars/NickMagidson/project-lynx.svg?style=for-the-badge
[stars-url]: https://github.com/NickMagidson/project-lynx/stargazers
[issues-shield]: https://img.shields.io/github/issues/NickMagidson/project-lynx.svg?style=for-the-badge
[issues-url]: https://github.com/NickMagidson/project-lynx/issues
[license-shield]: https://img.shields.io/github/license/NickMagidson/project-lynx.svg?style=for-the-badge
[license-url]: https://github.com/NickMagidson/project-lynx/blob/master/LICENSE.txt
[linkedin-shield]: https://img.shields.io/badge/-LinkedIn-black.svg?style=for-the-badge&logo=linkedin&colorB=555
[linkedin-url]: https://linkedin.com/in/linkedin_username
[product-screenshot]: ./brand-kit/screenshot.png
<!-- Shields.io badges. You can a comprehensive list with many more badges at: https://github.com/inttter/md-badges -->
