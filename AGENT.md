# Agent Instructions

- Run Python scripts, tests, compilation checks, and other Python validation only inside the project's Docker image. Do not use the host Python interpreter.
- Build or rebuild the image from the repository with `docker build -t pdf-tools:local .` before validating source changes.
- Run checks by invoking the Python executable in the image, for example: `docker run --rm --entrypoint python -v "$PWD:/app" -w /app pdf-tools:local ...`.
- Use bind mounts for test fixtures and generated files when needed; keep validation data out of the host Python environment.