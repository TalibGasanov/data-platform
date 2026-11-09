# Contributing

Thank you for helping improve data-platform! Bug reports, documentation
improvements, and code contributions are welcome.

## Report an issue

Before opening an issue, search the
[existing issues](https://github.com/TalibGasanov/data-platform/issues) to see
whether it has already been reported. For a bug, include:

- What you expected and what happened.
- Steps to reproduce the problem.
- Your operating system, Docker and Docker Compose versions, and relevant logs
  or error messages.

Remove credentials, personal information, and other sensitive data from reports
and logs. For a feature request, describe the problem you want to solve and
your proposed solution.

## Set up the project

1. Fork the repository on GitHub and clone your fork:

   ```bash
   git clone https://github.com/<your-username>/data-platform.git
   cd data-platform
   ```

2. Install Docker and Docker Desktop. The project README also lists Python
   3.10.12 for local development and testing.
3. Start the platform:

   ```bash
   docker compose up -d --build
   ```

See the [README](README.md) for the architecture, service URLs, storage
configuration, and additional setup details.

## Test your changes

With the platform running, execute the smoke test:

```bash
./scripts/smoke_test.sh
```

The script checks Kafka, the Spark master and worker, Kafka UI, SeaweedFS, and
Spark Connect queries with Delta writes and reads. It overwrites the
`_smoke_test` path in the configured S3 bucket and overwrites and then drops the
`smoke_tbl` table. Use a development environment without data you need to keep at
those locations. If a check fails, inspect the output and container logs, for
example with `docker compose logs`.

Add or update tests as appropriate and describe any additional manual checks in
your pull request. Stop the services when finished with `docker compose down`.
Avoid `docker compose down -v` unless you intend to delete the Docker volumes,
including bucket data.

## Submit a pull request

1. Create a branch in your fork for your change:

   ```bash
   git switch -c my-change
   ```

2. Make your changes, update relevant documentation, and test them.
3. Commit your changes and push the branch to your fork:

   ```bash
   git add <changed-files>
   git commit -m "Describe your change"
   git push -u origin my-change
   ```

4. Open a pull request from your fork's branch to the original repository's
   default branch. Explain what changed and why, link any related issue, and
   list the tests you ran and their results.
5. Respond to review feedback and push any follow-up commits to the same branch.

Please do not commit secrets, local data, or generated files. The project is
licensed under the [MIT License](LICENSE).
