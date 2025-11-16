# Structure of a DTProject

DTProjects have an agreed-upon file structure with known locations for source code, configuration files, dependency lists, etc.

## Meta-files

- `.dtproject`: Signals that this directory contains a Duckietown Project.
- `.gitignore`: List of files and directories ignored by git.
- `.dockerignore`: List of files and directories ignored by docker.
- `.bumpversion.cfg`: Configuration for bumpversion, used to perform semantic versioning on the project.

## Docker

- `Dockerfile`: Dockerfile building the project’s Docker image.
- `configurations.yaml`: Collection of Docker container configurations that can be used on this project.

## Source code

- `packages/`: This directory can contain both Python and Catkin packages.
- `launchers/`: Scripts that can be used as entry scripts inside the project’s Docker container.

## Dependencies

- `dependencies-apt.txt`: List of dependency packages that can be installed via apt.
- `dependencies-py3.dt.txt`: List of Duckietown-owned dependency packages that can be installed via pip.
- `dependencies-py3.txt`: List of third-party dependency packages that can be installed via pip.

## Assets and Documentation

- `assets/`: Store static assets in this directory. For example, configuration files you need to bake into the image.
- `docs/`: Contains a book project that can be used to write documentation about this project.
- `html/`: Hosts the HTML of the compiled documentation in `docs/`.

## Other

- `LICENSE.pdf`: The Duckietown Software Terms of Use.
- `README.md`: Brief description of the DTProject.
