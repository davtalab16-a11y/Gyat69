## 2024-05-24 - [Optimize Docker Build Caching]
**Learning:** Premature `COPY` commands (like copying an installation script before running `apt-get install`) invalidate the Docker layer cache unnecessarily. If the script changes, the entire package installation step has to be re-run, slowing down Codespace startup and testing significantly.
**Action:** Always place commands that change rarely (like installing OS packages) before commands that bring in repository files (`COPY` or `ADD`), unless the repository files are strictly required for the installation step.
