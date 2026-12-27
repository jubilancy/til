# Today I Learned

A fork of [simonw/til](https://github.com/simonw/til), Simon Willison's Today I Learned notes.

<!-- count starts -->583<!-- count ends --> TILs so far.

<!-- index starts -->
## github-actions

* [Only run GitHub Action on push to master / main](github-actions/only-master.md) - 2020-04-19
* [Dump out all GitHub Actions context](github-actions/dump-context.md) - 2020-04-19
* [Set environment variables for all steps in a GitHub Action](github-actions/set-environment-for-all-steps.md) - 2020-04-19
* [Commit a file if it changed](github-actions/commit-if-file-changed.md) - 2020-04-19
* [Running different steps on a schedule](github-actions/different-steps-on-a-schedule.md) - 2020-04-20
* [Updating a Markdown table of contents with a GitHub Action](github-actions/markdown-table-of-contents.md) - 2020-07-22
* [Using grep to write tests in CI](github-actions/grep-tests.md) - 2020-08-19
* [Skipping a GitHub Actions step without failing](github-actions/continue-on-error.md) - 2020-08-22
* [Open a debugging shell in GitHub Actions with tmate](github-actions/debug-tmate.md) - 2020-09-14
* [Talking to a PostgreSQL service container from inside a Docker container](github-actions/service-containers-docker.md) - 2020-09-18
* [Using Prettier to check JavaScript code style in GitHub Actions](github-actions/prettier-github-actions.md) - 2020-12-31
* [Running tests against PostgreSQL in a service container](github-actions/postgresq-service-container.md) - 2021-02-23
* [Installing different PostgreSQL server versions in GitHub Actions](github-actions/different-postgresql-versions.md) - 2021-07-05
* [Attaching a generated file to a GitHub release using Actions](github-actions/attach-generated-file-to-release.md) - 2021-09-07
* [Storing files in an S3 bucket between GitHub Actions runs](github-actions/s3-bucket-github-actions.md) - 2021-12-07
* [Testing against Python 3.11 preview using GitHub Actions](github-actions/python-3-11.md) - 2022-02-02
* [Using the GitHub Actions cache with npx and no package.json](github-actions/npm-cache-with-npx-no-package.md) - 2022-03-22
* [Deploying a live Datasette demo when the tests pass](github-actions/deploy-live-demo-when-tests-pass.md) - 2022-03-27
* [GitHub Actions job summaries](github-actions/job-summaries.md) - 2022-05-17
* [Optimizing PNGs in GitHub Actions using Oxipng](github-actions/oxipng.md) - 2022-05-18
* [Conditionally running a second job in a GitHub Actions workflow](github-actions/conditionally-run-a-second-job.md) - 2022-07-11
* [Ensure labels exist in a GitHub repository](github-actions/ensure-labels.md) - 2022-09-25
* [actions/setup-python caching for setup.py projects](github-actions/cache-setup-py.md) - 2022-11-28
* [Running tests against multiple versions of a Python dependency in GitHub Actions](github-actions/running-tests-against-multiple-verisons-of-dependencies.md) - 2023-09-15
* [Serving a JavaScript project built using Vite from GitHub Pages](github-actions/vite-github-pages.md) - 2023-10-23
* [GitHub Actions, Issues and Pages to build a daily planner](github-actions/daily-planner.md) - 2024-01-01
* [Creating GitHub repository labels with an Actions workflow](github-actions/creating-github-labels.md) - 2024-02-09
* [Running cog automatically against GitHub pull requests](github-actions/cog.md) - 2024-11-06
* [Building and deploying a custom site using GitHub Actions and GitHub Pages](github-actions/github-pages.md) - 2025-03-18
* [Using uvx in GitHub Actions in a cache-friendly way](github-actions/uvx-github-actions-cache.md) - 2026-07-13

## python

* [Convert a datetime object to UTC without using pytz](python/convert-to-utc-without-pytz.md) - 2020-04-19
* [macOS Catalina sort-of includes Python 3](python/macos-catalina-sort-of-ships-with-python3.md) - 2020-04-21
* [Generated a summary of nested JSON data](python/generate-nested-json-summary.md) - 2020-04-28
* [Installing and upgrading Datasette plugins with pipx](python/installing-upgrading-plugins-with-pipx.md) - 2020-05-04
* [Use setup.py to install platform-specific dependencies](python/platform-specific-dependencies.md) - 2020-05-05
* [Build the official Python documentation locally](python/build-official-docs.md) - 2020-05-08
* [Introspecting Python function parameters](python/introspect-function-parameters.md) - 2020-05-27
* [Password hashing in Python with pbkdf2](python/password-hashing-with-pbkdf2.md) - 2020-07-13
* [How to call pip programatically from Python](python/call-pip-programatically.md) - 2020-08-11
* [Outputting JSON with reduced floating point precision](python/json-floating-point.md) - 2020-08-21
* [Debugging a Click application using pdb](python/debug-click-with-pdb.md) - 2020-09-03
* [Understanding option names in Click](python/click-option-names.md) - 2020-09-22
* [Explicit file encodings using click.File](python/click-file-encoding.md) - 2020-10-16
* [Decorators with optional arguments](python/decorators-with-optional-arguments.md) - 2020-10-28
* [Running Python code in a subprocess with a time limit](python/subprocess-time-limit.md) - 2020-12-06
* [Controlling the style of dumped YAML using PyYAML](python/style-yaml-dump.md) - 2020-12-07
* [Relinquishing control in Python asyncio](python/yielding-in-asyncio.md) - 2020-12-29
* [Packaging a Python app as a standalone binary with PyInstaller](python/packaging-pyinstaller.md) - 2021-01-04
* [Handling CSV files with wide columns in Python](python/csv-error-column-too-large.md) - 2021-02-15
* [Using io.BufferedReader to peek against a non-peekable stream](python/io-bufferedreader.md) - 2021-02-15
* [Tracing every executed Python statement](python/tracing-every-statement.md) - 2021-03-21
* [Check spelling using codespell](python/codespell.md) - 2021-08-03
* [Find local variables in the traceback for an exception](python/find-local-variables-in-exception-traceback.md) - 2021-08-09
* [Using Fabric with an SSH public key](python/fabric-ssh-key.md) - 2021-10-06
* [Using the sqlite3 Python module in Pyodide - Python WebAssembly](python/sqlite-in-pyodide.md) - 2021-10-18
* [Planning parallel downloads with TopologicalSorter](python/graphlib-topologicalsorter.md) - 2021-11-16
* [Using cog to update --help in a Markdown README file](python/cog-to-update-help-in-readme.md) - 2021-11-18
* [Ignoring a line in both flake8 and mypy](python/ignore-both-flake8-and-mypy.md) - 2021-11-30
* [__init_subclass__](python/init-subclass.md) - 2021-12-03
* [Using C_INCLUDE_PATH to install Python packages](python/using-c-include-path-to-install-python-packages.md) - 2021-12-09
* [Safely outputting JSON](python/safe-output-json.md) - 2021-12-17
* [Annotated explanation of David Beazley's dataklasses](python/annotated-dataklasses.md) - 2021-12-19
* [Streaming indented output of a JSON array](python/output-json-array-streaming.md) - 2022-01-17
* [Generating a calendar week grid with the Python Calendar module](python/calendar-weeks.md) - 2022-03-31
* [Efficiently copying a file](python/copy-file.md) - 2022-05-13
* [Freezing requirements with pip-tools](python/pip-tools.md) - 2022-07-14
* [struct endianness in Python](python/struct-endianness.md) - 2022-07-28
* [Defining setup.py dependencies using a URL](python/setup-py-from-url.md) - 2022-08-13
* [Running PyPy on macOS using Homebrew](python/pypy-macos.md) - 2022-09-14
* [Using psutil to investigate "Too many open files"](python/too-many-open-files-psutil.md) - 2022-10-13
* [Simple load testing with Locust](python/locust.md) - 2022-10-22
* [os.remove() on Windows fails if the file is already open](python/os-remove-windows.md) - 2022-10-25
* [The pdb interact command](python/pdb-interact.md) - 2022-10-31
* [Upgrading a pipx application to an alpha version](python/pipx-alpha.md) - 2023-01-11
* [Installing lxml for Python on an M1/M2 Mac](python/lxml-m1-mac.md) - 2023-01-27
* [Calculating embeddings with gtr-t5-large in Python](python/gtr-t5-large.md) - 2023-01-31
* [A few notes on Rye](python/rye.md) - 2023-04-26
* [The location of the pip cache directory](python/pip-cache.md) - 2023-04-28
* [TOML in Python](python/toml.md) - 2023-06-26
* [CLI tools hidden in the Python standard library](python/stdlib-cli-tools.md) - 2023-06-28
* [Python packages with pyproject.toml and nothing else](python/pyproject.md) - 2023-07-07
* [Quickly testing code in a different Python version using pyenv](python/quick-testing-pyenv.md) - 2023-07-10
* [Using tree-sitter with Python](python/tree-sitter.md) - 2023-07-13
* [Protocols in Python](python/protocols.md) - 2023-07-26
* [Checking if something is callable or async callable in Python](python/callable.md) - 2023-08-04
* [A simple pattern for inlining binary content in a Python script](python/inlining-binary-data.md) - 2023-08-19
* [Using pprint() to print dictionaries while preserving their key order](python/pprint-no-sort-dicts.md) - 2024-01-14
* [Getting Python MD5 to work with FIPS systems](python/md5-fips.md) - 2024-02-13
* [Programmatically comparing Python version strings](python/comparing-version-numbers.md) - 2024-03-17
* [Trying out free-threaded Python on macOS](python/trying-free-threaded-python.md) - 2024-07-12
* [Using uv to develop Python command-line applications](uv/uv-cli-apps.md) - 2024-10-23
* [Installing flash-attn without compiling it](python/installing-flash-attention.md) - 2024-10-24
* [Fixes for datetime UTC warnings in Python](python/utc-warning-fix.md) - 2024-12-12
* [Geocoding from Python on macOS using pyobjc-framework-CoreLocation](python/pyobjc-framework-corelocation.md) - 2025-01-26
* [Trying out Python packages with ipython and uvx](python/itry.md) - 2025-02-13
* [Testing different Python versions with uv with-editable and uv-test](uv/uv-tests.md) - 2025-10-08

## zeit-now

* [Running a Python ASGI app on Vercel](zeit-now/python-asgi-on-now-v2.md) - 2020-04-19
* [Redirecting all paths on a Vercel instance](zeit-now/redirecting-all-paths-on-vercel.md) - 2021-03-27

## sqlite

* [Lag window function in SQLite](sqlite/lag-window-function.md) - 2020-04-19
* [Null case comparisons in SQLite](sqlite/null-case.md) - 2020-04-21
* [Compile a new sqlite3 binary on Ubuntu](sqlite/compile-sqlite3-ubuntu.md) - 2020-04-30
* [List all columns in a SQLite database](sqlite/list-all-columns-in-a-database.md) - 2020-05-06
* [Using LD_PRELOAD to run any version of SQLite with Python](sqlite/ld-preload.md) - 2020-06-17
* [SQLite BLOB literals](sqlite/blob-literals.md) - 2020-07-29
* [Enabling WAL mode for SQLite database files](sqlite/enabling-wal-mode.md) - 2020-08-09
* [Compiling the SQLite spellfix.c module on macOS](sqlite/compile-spellfix-osx.md) - 2020-09-19
* [Figuring out if a text value in SQLite is a valid integer or float](sqlite/text-value-is-integer-or-float.md) - 2020-09-27
* [Replicating SQLite with rqlite](sqlite/replicating-rqlite.md) - 2020-12-28
* [Identifying column combination patterns in a SQLite table](sqlite/column-combinations.md) - 2021-01-12
* [Fixing broken text encodings with sqlite-transform and ftfy](sqlite/fixing-column-encoding-with-ftfy-and-sqlite-transform.md) - 2021-01-18
* [Splitting on commas in SQLite](sqlite/splitting-commas-sqlite.md) - 2021-02-01
* [Querying for items stored in UTC that were created on a Thursday in PST](sqlite/utc-items-on-thursday-in-pst.md) - 2021-03-12
* [Using pysqlite3 on macOS](sqlite/pysqlite3-on-macos.md) - 2021-07-10
* [Importing CSV data into SQLite with .import](sqlite/import-csv.md) - 2021-07-13
* [SQLite aggregate filter clauses](sqlite/sqlite-aggregate-filter-clauses.md) - 2021-08-04
* [Building a specific version of SQLite with pysqlite on macOS/Linux](sqlite/build-specific-sqlite-pysqlite-macos.md) - 2021-08-14
* [Track timestamped changes to a SQLite table using triggers](sqlite/track-timestamped-changes-to-a-table.md) - 2021-08-19
* [json_extract() path syntax in SQLite](sqlite/json-extract-path.md) - 2022-01-18
* [Ordered group_concat() in SQLite](sqlite/ordered-group-concat.md) - 2022-02-06
* [Combining substr and instr to extract text](sqlite/substr-instr.md) - 2022-02-15
* [The simplest recursive CTE](sqlite/simple-recursive-cte.md) - 2022-03-20
* [Counting SQLite virtual machine operations](sqlite/counting-vm-ops.md) - 2022-03-20
* [One-liner for running queries against CSV files with SQLite](sqlite/one-line-csv-operations.md) - 2022-06-20
* [Related content with SQLite FTS and a Datasette template function](sqlite/related-content.md) - 2022-07-31
* [Trying out SQLite extensions on macOS](sqlite/trying-macos-extensions.md) - 2022-08-03
* [Sort by number of JSON intersections](sqlite/sort-by-number-of-json-intersections.md) - 2022-08-17
* [Seeing which functions are unique to a specific SQLite / Datasette instance](sqlite/function-list.md) - 2022-08-23
* [SQLite VACUUM: database or disk is full](sqlite/vacum-disk-full.md) - 2022-08-29
* [Returning related rows in a single SQL query using JSON](sqlite/related-rows-single-query.md) - 2022-09-16
* [Finding the SQLite version used by Web SQL in Chrome](sqlite/sqlite-version-websql-chrome.md) - 2022-10-28
* [SQLite can use more than one index for a query](sqlite/multiple-indexes.md) - 2022-12-11
* [Comparing database rows before and after with SQLite JSON functions](sqlite/compare-before-after-json.md) - 2022-12-14
* [Geopoly in SQLite](sqlite/geopoly.md) - 2023-01-04
* [Loading SQLite extensions in Python on macOS](sqlite/sqlite-extensions-python-macos.md) - 2023-01-07
* [SQLite pragma_function_list()](sqlite/pragma-function-list.md) - 2023-01-27
* [Combining CTEs and VALUES in SQLite](sqlite/cte-values.md) - 2023-01-29
* [The SQLite now argument is stable within the same query](sqlite/now-argument-stability.md) - 2023-02-05
* [Subqueries in select expressions in SQLite - also window functions](sqlite/subqueries-in-select.md) - 2023-02-08
* [Copy tables between SQLite databases](sqlite/copy-tables-between-databases.md) - 2023-04-03
* [Saving an in-memory SQLite database to a file in Python](sqlite/python-sqlite-memory-to-file.md) - 2023-04-08
* [Unix timestamp in milliseconds in SQLite](sqlite/unix-timestamp-milliseconds-sqlite.md) - 2023-04-08
* [Comparing two training datasets using sqlite-utils](sqlite/comparing-datasets.md) - 2023-05-23
* [A one-liner to output details of the current Python's SQLite](sqlite/python-sqlite-environment.md) - 2023-08-19
* [Calculating the size of a SQLite database file using SQL](sqlite/database-file-size.md) - 2023-08-21
* [Compile and run a new SQLite version with the existing sqlite3 Python library on macOS](sqlite/sqlite-version-macos-python.md) - 2023-08-22
* [Trying out cr-sqlite on macOS](sqlite/cr-sqlite-macos.md) - 2023-09-12
* [Geospatial SQL queries in SQLite using TG, sqlite-tg and datasette-sqlite-tg](sqlite/sqlite-tg.md) - 2023-09-25
* [Running Steampipe extensions in sqlite-utils and Datasette](sqlite/steampipe.md) - 2023-12-20
* [Tracking SQLite table history using a JSON audit log](sqlite/json-audit-log.md) - 2024-02-26
* [SQLite timestamps with floating point seconds](sqlite/floating-point-seconds.md) - 2024-03-13
* [Using sqlite-vec with embeddings in sqlite-utils and Datasette](sqlite/sqlite-vec.md) - 2024-08-11
* [Compiling and running sqlite3-rsync](sqlite/compile-sqlite3-rsync.md) - 2024-10-04
* [SQLite triggers](sqlite/sqlite-triggers.md) - 2025-05-09

## presenting

* [Using macOS stickies to display a workshop link on the screen](presenting/stickies-for-workshop-links.md) - 2020-04-20

## macos

* [Running pip install -e .[test] in zsh on macOS Catalina](macos/zsh-pip-install.md) - 2020-04-21
* [Get Skitch working on Catalina](macos/skitch-catalina.md) - 2020-04-21
* [Close terminal window on Ctrl+D for macOS](macos/close-terminal-on-ctrl-d.md) - 2020-04-21
* [Fixing "compinit: insecure directories" error](macos/fixing-compinit-insecure-directories.md) - 2020-04-26
* [Finding the largest SQLite files on a Mac](macos/find-largest-sqlite.md) - 2020-08-19
* [Shrinking PNG files with pngquant and oxipng](macos/shrinking-pngs-with-pngquant-and-oxipng.md) - 2021-02-07
* [Running Docker on an M1 Mac](macos/running-docker-on-remote-m1.md) - 2021-05-25
* [Using lsof on macOS](macos/lsof-macos.md) - 2021-12-11
* [Installing Python on macOS with the official Python installer](macos/python-installer-macos.md) - 2022-02-28
* [Trick Apple Photos into letting you access your video files](macos/apple-photos-large-files.md) - 2022-04-12
* [Seeing files opened by a process using opensnoop](macos/open-files-with-opensnoop.md) - 2022-04-26
* [Atuin for zsh shell history in SQLite](macos/atuin.md) - 2022-04-26
* [Driving an external display from a Mac laptop](macos/external-display-laptop.md) - 2022-09-10
* [Browse files (including SQLite databases) on your iPhone with ifuse](macos/ifuse-iphone.md) - 2022-09-13
* [sips: Scriptable image processing system](macos/sips.md) - 2023-02-18
* [Using fs_usage to see what files a process is using](macos/fs-usage.md) - 2023-06-15
* [Syncing slide images and audio in iMovie](macos/imovie-slides-and-audio.md) - 2023-06-15
* [Local wildcard DNS on macOS with dnsmasq](macos/wildcard-dns-dnsmasq.md) - 2023-06-30
* [Downloading partial YouTube videos with ffmpeg](macos/downloading-partial-youtube-videos.md) - 2023-08-26
* [Grabbing a transcript of a short snippet of a YouTube video with MacWhisper](macos/quick-whisper-youtube.md) - 2023-11-30
* [Editing an iPhone home screen using macOS](macos/edit-ios-home-screen.md) - 2023-12-11
* [impaste: pasting images to piped commands on macOS](macos/impaste.md) - 2024-04-04
* [A script to capture frames from a QuickTime video](macos/quicktime-capture-script.md) - 2024-04-16
* [Transcribing MP3s with whisper-cpp on macOS](macos/whisper-cpp.md) - 2024-04-26
* [Accessing 1Password items from the terminal](macos/1password-terminal.md) - 2024-07-09
* [Converting ORF raw files to JPEG on macOS](macos/orf-to-jpeg.md) - 2025-06-26

## cloudrun

* [Use labels on Cloud Run services for a billing breakdown](cloudrun/use-labels-for-billing-breakdown.md) - 2020-04-21
* [How to deploy a folder with a Dockerfile to Cloud Run](cloudrun/ship-dockerfile-to-cloud-run.md) - 2020-08-04
* [Using the gcloud run services list command](cloudrun/gcloud-run-services-list.md) - 2020-09-01
* [Listing files uploaded to Cloud Build](cloudrun/listing-cloudbuild-files.md) - 2021-04-14
* [Switching between gcloud accounts](cloudrun/multiple-gcloud-accounts.md) - 2021-05-18
* [Increasing the time limit for a Google Cloud Scheduler task](cloudrun/increase-cloud-scheduler-time-limit.md) - 2021-07-08
* [Tailing Google Cloud Run request logs and importing them into SQLite](cloudrun/tailing-cloud-run-request-logs.md) - 2021-08-09
* [Using build-arg variables with Cloud Run deployments](cloudrun/using-build-args-with-cloud-run.md) - 2021-11-19

## tailscale

* [Restricting SSH connections to devices within a Tailscale network](tailscale/lock-down-sshd.md) - 2020-04-23
* [Using a Tailscale exit node with GitHub Actions](tailscale/tailscale-github-actions.md) - 2025-02-22

## pytest

* [Session-scoped temporary directories in pytest](pytest/session-scoped-tmp.md) - 2020-04-26
* [How to mock httpx using pytest-mock](pytest/mock-httpx.md) - 2020-04-29
* [Asserting a dictionary is a subset of another dictionary](pytest/assert-dictionary-subset.md) - 2020-05-28
* [Registering temporary pluggy plugins inside tests](pytest/registering-plugins-in-tests.md) - 2020-07-21
* [Code coverage using pytest and codecov.io](pytest/pytest-code-coverage.md) - 2020-08-15
* [Start a server in a subprocess during a pytest session](pytest/subprocess-server.md) - 2020-08-31
* [Using VCR and pytest with pytest-recording](pytest/pytest-recording-vcr.md) - 2021-11-02
* [Quick and dirty mock testing with mock_calls](pytest/pytest-mock-calls.md) - 2021-11-02
* [Writing pytest tests against tools written with argparse](pytest/pytest-argparse.md) - 2022-01-08
* [Testing a Click app with streaming input](pytest/test-click-app-with-streaming-input.md) - 2022-01-09
* [Opt-in integration tests with pytest --integration](pytest/only-run-integration.md) - 2022-01-26
* [pytest coverage with context](pytest/coverage-with-context.md) - 2022-03-04
* [Async fixtures with pytest-asyncio](pytest/async-fixtures.md) - 2022-03-19
* [Treating warnings as errors in pytest](pytest/treat-warnings-as-errors.md) - 2022-04-01
* [Using pytest and Playwright to test a JavaScript web application](pytest/playwright-pytest.md) - 2022-07-24
* [Mocking a Textract LimitExceededException with boto](pytest/mocking-boto.md) - 2022-08-07
* [Show files opened by pytest tests](pytest/show-files-opened-by-tests.md) - 2022-12-11
* [Mocking subprocess with pytest-subprocess](pytest/pytest-subprocess.md) - 2023-03-08
* [Snapshot testing with Syrupy](pytest/syrupy.md) - 2023-09-26
* [Mocking Stripe signature checks in a pytest fixture](pytest/pytest-stripe-signature.md) - 2024-07-01
* [Using namedtuple for pytest parameterized tests](pytest/namedtuple-parameterized-tests.md) - 2024-08-31
* [Running pytest against a specific Python version with uv run](uv/pytest-uv.md) - 2025-02-04
* [A tip for debugging pytest-httpx](pytest/pytest-httpx-debug.md) - 2025-05-28
* [Subtests in pytest 9.0.0+](pytest/subtests.md) - 2025-12-04

## github

* [Accessing repository dependencies in the GitHub GraphQL API](github/dependencies-graphql-api.md) - 2020-04-30
* [Paginating through the GitHub GraphQL API with Python](github/graphql-pagination-python.md) - 2020-07-09
* [Searching for repositories by topic using the GitHub GraphQL API](github/graphql-search-topics.md) - 2020-10-09
* [Bulk fetching repository details with the GitHub GraphQL API](github/bulk-repo-github-graphql.md) - 2021-01-17
* [Syntax highlighting Python console examples with GFM](github/syntax-highlighting-python-console.md) - 2021-01-18
* [Transferring a GitHub issue from a private to a public repository](github/transfer-issue-private-to-public.md) - 2021-12-22
* [Configuring Dependabot for a Python project](github/dependabot-python-setup.md) - 2022-01-14
* [Setting up a custom subdomain for a GitHub Pages site](github/custom-subdomain-github-pages.md) - 2022-05-04
* [Reporting bugs in GitHub to GitHub](github/reporting-bugs.md) - 2022-07-07
* [Migrating a GitHub wiki from one repository to another](github/migrate-github-wiki.md) - 2022-07-28
* [Clone, edit and push files that live in a Gist](github/clone-and-push-gist.md) - 2022-09-08
* [GitHub Pages: The Missing Manual](github/github-pages.md) - 2022-10-31
* [Finding uses of an API with the new GitHub Code Search](github/github-code-search-api-uses.md) - 2022-12-08
* [Bulk editing status in GitHub Projects](github/bulk-edit-github-projects.md) - 2023-06-29
* [Running a Django and PostgreSQL development environment in GitHub Codespaces](github/django-postgresql-codespaces.md) - 2023-08-10
* [Assistance with release notes using GitHub Issues](github/release-note-assistance.md) - 2024-08-05
* [Publishing a Docker container for Microsoft Edit to the GitHub Container Registry](github/container-registry.md) - 2025-06-21
* [Configuring GitHub Codespaces using devcontainers](github/codespaces-devcontainers.md) - 2025-08-12
* [Downloading archived Git repositories from archive.softwareheritage.org](github/software-archive-recovery.md) - 2025-12-30

## node

* [Constant-time comparison of strings in Node](node/constant-time-compare-strings.md) - 2020-05-01

## firefox

* [Search across all loaded resources in Firefox](firefox/search-across-all-resources.md) - 2020-05-05

## markdown

* [Converting HTML and rich-text to Markdown](markdown/converting-to-markdown.md) - 2020-05-09
* [Rendering Markdown with the GitHub Markdown API](markdown/github-markdown-api.md) - 2020-08-22
* [Useful Markdown extensions in Python](markdown/markdown-extensions-python.md) - 2021-04-03

## pypi

* [Adding project links to PyPI](pypi/project-links.md) - 2020-05-11
* [Publish releases to PyPI from GitHub Actions without a password or token](pypi/pypi-releases-from-github.md) - 2024-01-14

## asgi

* [Writing tests for the ASGI lifespan protocol with HTTPX](asgi/lifespan-test-httpx.md) - 2020-06-29

## heroku

* [Using heroku pg:pull to restore a backup to a macOS laptop](heroku/pg-pull.md) - 2020-07-10
* [Upgrading a Heroku PostgreSQL database with pg:copy](heroku/pg-upgrade.md) - 2020-07-20
* [Programatically accessing Heroku PostgreSQL from GitHub Actions](heroku/programatic-access-postgresql.md) - 2020-08-18

## javascript

* [Implementing a "copy to clipboard" button](javascript/copy-button.md) - 2020-07-23
* [Working around the size limit for nodeValue in the DOM](javascript/working-around-nodevalue-size-limit.md) - 2020-08-21
* [Dynamically loading multiple assets with a callback](javascript/dynamically-loading-assets.md) - 2020-08-21
* [Minifying JavaScript with npx uglify-js](javascript/minifying-uglify-npx.md) - 2020-08-30
* [Manipulating query strings with URLSearchParams](javascript/manipulating-query-params.md) - 2020-10-04
* [Writing JavaScript that responds to media queries](javascript/javascript-that-responds-to-media-queries.md) - 2020-10-21
* [Dropdown menu with details summary](javascript/dropdown-menu-with-details-summary.md) - 2020-10-31
* [Using Jest without a package.json](javascript/jest-without-package-json.md) - 2020-12-30
* [Scroll page to form if there are errors](javascript/scroll-to-form-if-errors.md) - 2021-05-08
* [Preventing double form submissions with JavaScript](javascript/preventing-double-form-submission.md) - 2021-07-08
* [Loading lit from Skypack](javascript/lit-with-skypack.md) - 2021-09-21
* [Using Tesseract.js to OCR every image on a page](javascript/tesseract-ocr-javascript.md) - 2021-11-09
* [JavaScript date objects](javascript/javascript-date-objects.md) - 2022-01-16
* [Creating a tiled zoomable image with OpenSeadragon and vips](javascript/openseadragon.md) - 2022-08-12
* [Copy rich text to the clipboard](javascript/copy-rich-text-to-clipboard.md) - 2023-03-10
* [Using packages from JSR with esbuild](javascript/jsr-esbuild.md) - 2024-03-02

## django

* [PostgreSQL full-text search in the Django Admin](django/postgresql-full-text-search-admin.md) - 2020-07-25
* [Adding extra read-only information to a Django admin change page](django/extra-read-only-admin-information.md) - 2021-02-25
* [Writing tests for the Django admin with pytest-django](django/testing-django-admin-with-pytest.md) - 2021-03-02
* [Show the timezone for datetimes in the Django admin](django/show-timezone-in-django-admin.md) - 2021-03-02
* [Pretty-printing all read-only JSON in the Django admin](django/pretty-print-json-admin.md) - 2021-03-07
* [How to almost get facet counts in the Django admin](django/almost-facet-counts-django-admin.md) - 2021-03-11
* [Efficient bulk deletions in Django](django/efficient-bulk-deletions-in-django.md) - 2021-04-09
* [Enabling the fuzzystrmatch extension in PostgreSQL with a Django migration](django/migration-postgresql-fuzzystrmatch.md) - 2021-04-18
* [Usable horizontal scrollbars in the Django admin for mouse users](django/django-admin-horizontal-scroll.md) - 2021-04-20
* [Filter by comma-separated values in the Django admin](django/filter-by-comma-separated-values.md) - 2021-04-21
* [Django Admin action for exporting selected rows as CSV](django/export-csv-from-django-admin.md) - 2021-04-25
* [migrations.RunSQL.noop for reversible SQL migrations](django/migrations-runsql-noop.md) - 2021-05-02
* [Enabling a gin index for faster LIKE queries](django/enabling-gin-index.md) - 2021-05-16
* [Django data migration using a PostgreSQL CTE](django/migration-using-cte.md) - 2021-05-17
* [Using just with Django](django/just-with-django.md) - 2022-06-06
* [Adding a Datasette ASGI app to Django](django/datasette-django.md) - 2022-10-20
* [Building a blog in Django](django/building-a-blog-in-django.md) - 2023-08-15
* [Using pytest-django with a reusable Django application](django/pytest-django.md) - 2024-08-07
* [Building an automatically updating live blog in Django](django/live-blog.md) - 2024-10-02

## docker

* [Attaching a bash shell to a running Docker container](docker/attach-bash-to-running-container.md) - 2020-08-10
* [Running gdb against a Python process in a running Docker container](docker/gdb-python-docker.md) - 2021-03-21
* [Installing packages from Debian unstable in a Docker image based on stable](docker/debian-unstable-packages.md) - 2021-03-22
* [Docker Compose for Django development](docker/docker-compose-for-django-development.md) - 2021-05-24
* [Allowing a container in Docker Desktop for Mac to talk to a PostgreSQL server on the host machine](docker/docker-for-mac-container-to-postgresql-on-host.md) - 2022-03-31
* [Testing things in Fedora using Docker](docker/test-fedora-in-docker.md) - 2022-07-27
* [Emulating a big-endian s390x with QEMU](docker/emulate-s390x-with-qemu.md) - 2022-07-29
* [Run pytest against a specific Python version using Docker](docker/pytest-docker.md) - 2022-09-05
* [Using pipenv and Docker](docker/pipenv-and-docker.md) - 2022-11-28

## homebrew

* [Packaging a Python CLI tool for Homebrew](homebrew/packaging-python-cli-for-homebrew.md) - 2020-08-11
* [Browsing your local git checkout of homebrew-core](homebrew/homebrew-core-local-git-checkout.md) - 2020-08-27
* [Upgrading Python Homebrew packages using pip](homebrew/upgrading-python-homebrew-packages.md) - 2020-10-14
* [Running a MySQL server using Homebrew](homebrew/mysql-homebrew.md) - 2021-06-11
* [Running the latest SQLite in Datasette using Homebrew](homebrew/latest-sqlite.md) - 2022-02-28
* [Automatically maintaining Homebrew formulas using GitHub Actions](homebrew/auto-formulas-github-actions.md) - 2023-06-21
* [Upgrading Homebrew and avoiding the failed to verify attestation error](homebrew/no-verify-attestations.md) - 2024-10-09

## zsh

* [Customizing my zsh prompt](zsh/custom-zsh-prompt.md) - 2020-08-12
* [Passing command arguments using heredoc syntax](zsh/argument-heredoc.md) - 2022-07-07

## readthedocs

* [Pointing a custom subdomain at Read the Docs](readthedocs/custom-subdomain.md) - 2020-08-14
* [Read the Docs Search API](readthedocs/readthedocs-search-api.md) - 2020-08-16
* [Using custom Sphinx templates on Read the Docs](readthedocs/custom-sphinx-templates.md) - 2020-12-07
* [Promoting the stable version of the documentation using rel=canonical](readthedocs/documentation-seo-canonical.md) - 2022-01-20
* [Linking from /latest/ to /stable/ on Read The Docs](readthedocs/link-from-latest-to-stable.md) - 2022-01-20
* [Updating stable docs in ReadTheDocs without pushing a release](readthedocs/stable-docs.md) - 2023-08-20
* [Running pip install '.[docs]' on ReadTheDocs](readthedocs/pip-install-docs.md) - 2023-11-24

## ics

* [Providing a "subscribe in Google Calendar" link for an ics feed](ics/google-calendar-ics-subscribe-link.md) - 2020-08-21

## svg

* [Creating a dynamic line chart with SVG](svg/dynamic-line-chart.md) - 2020-08-22

## linux

* [Piping echo to a file owned by root using sudo and tee](linux/echo-pipe-to-file-su.md) - 2020-08-24
* [Basic strace to see what a process is doing](linux/basic-strace.md) - 2020-09-07
* [Enabling a user to execute a specific command as root without a password](linux/allow-sudo-without-password-specific-command.md) - 2022-02-13
* [Using iconv to convert the text encoding of a file](linux/iconv.md) - 2022-06-14

## jq

* [Converting Airtable JSON for use with sqlite-utils using jq](jq/reformatting-airtable-json.md) - 2020-08-28
* [Loading radio.garden into SQLite using jq](jq/radio-garden-jq.md) - 2021-02-17
* [Flattening nested JSON objects with jq](jq/flatten-nested-json-objects-jq.md) - 2021-03-11
* [Converting no-decimal-point latitudes and longitudes using jq](jq/convert-no-decimal-point-latitude-jq.md) - 2021-03-11
* [Turning an array of arrays into objects with jq](jq/array-of-array-to-objects.md) - 2021-05-25
* [Extracting objects recursively with jq](jq/extracting-objects-recursively.md) - 2021-07-24
* [Convert git log output to JSON using jq](jq/git-log-json.md) - 2023-03-25
* [Combined release notes from GitHub with jq and paginate-json](jq/combined-github-release-notes.md) - 2023-08-12

## bash

* [Looping over comma-separated values in Bash](bash/loop-over-csv.md) - 2020-09-01
* [Escaping strings in Bash using !:q](bash/escaping-a-string.md) - 2020-10-01
* [Escaping a SQL query to use with curl and Datasette](bash/escaping-sql-for-curl-to-datasette.md) - 2020-12-08
* [Skipping CSV rows with odd numbers of quotes using ripgrep](bash/skip-csv-rows-with-odd-numbers.md) - 2020-12-11
* [Finding CSV files that start with a BOM using ripgrep](bash/finding-bom-csv-files-with-ripgrep.md) - 2021-05-28
* [nullglob in bash](bash/nullglob-in-bash.md) - 2022-02-14
* [Using awk to add a prefix](bash/use-awk-to-add-a-prefix.md) - 2022-04-08
* [Ignoring errors in a section of a Bash script](bash/ignore-errors.md) - 2022-06-27
* [Start, test, then stop a localhost web server in a Bash script](bash/start-test-then-stop-server.md) - 2022-12-17
* [Running multiple servers in a single Bash script](bash/multiple-servers.md) - 2023-08-16
* [A shell script for running Go one-liners](bash/go-script.md) - 2023-08-20

## typescript

* [Very basic tsc usage](typescript/basic-tsc.md) - 2020-09-06

## aws

* [Display EC2 instance costs per month](aws/instance-costs-per-month.md) - 2020-09-06
* [Recovering data from AWS Lightsail using EC2](aws/recovering-lightsail-data.md) - 2021-01-16
* [Adding a CORS policy to an S3 bucket](aws/s3-cors.md) - 2022-01-04
* [Helper function for pagination using AWS boto3](aws/helper-for-boto-aws-pagination.md) - 2022-01-19
* [Running OCR against a PDF file with AWS Textract](aws/ocr-pdf-textract.md) - 2022-06-28
* [Using boto3 from the command line](aws/boto-command-line.md) - 2022-08-02
* [Athena error: The specified key does not exist](aws/athena-key-does-not-exist.md) - 2022-09-27
* [Querying newline-delimited JSON logs using AWS Athena](aws/athena-newline-json.md) - 2022-10-06
* [Using S3 triggers to maintain a list of files in DynamoDB](aws/s3-triggers-dynamodb.md) - 2025-02-19

## jinja

* [Turning on Jinja autoescaping when using Template() directly](jinja/autoescape-template.md) - 2020-09-18
* [Formatting thousands in Jinja](jinja/format-thousands.md) - 2022-06-08
* [Custom Jinja template tags with attributes](jinja/custom-jinja-tags-with-attributes.md) - 2023-07-01

## selenium

* [Installing Selenium for Python on macOS with ChromeDriver](selenium/selenium-python-macos.md) - 2020-10-02
* [Using async/await in JavaScript in Selenium](selenium/async-javascript-in-selenium.md) - 2020-10-02

## digitalocean

* [Running Datasette on DigitalOcean App Platform](digitalocean/datasette-on-digitalocean-app-platform.md) - 2020-10-06

## datasette

* [Redirects for Datasette](datasette/redirects-for-datasette.md) - 2020-11-25
* [Serving MBTiles with datasette-media](datasette/serving-mbtiles.md) - 2021-02-03
* [Querying for GitHub issues open for less than 60 seconds](datasette/issues-open-for-less-than-x-seconds.md) - 2021-03-12
* [Running Datasette on Replit](datasette/datasette-on-replit.md) - 2021-05-02
* [Searching all columns of a table in Datasette](datasette/search-all-columns-trick.md) - 2021-08-23
* [Reusing an existing Click tool with register_commands](datasette/reuse-click-for-register-commands.md) - 2021-11-29
* [Crawling Datasette with Datasette](datasette/crawling-datasette-with-datasette.md) - 2022-02-27
* [Registering new Datasette plugin hooks by defining them in other plugins](datasette/register-new-plugin-hooks.md) - 2022-06-17
* [Writing a Datasette CLI plugin that mostly duplicates an existing command](datasette/plugin-modifies-command.md) - 2022-10-22
* [Writing a CLI utility that is also a Datasette plugin](datasette/cli-tool-that-is-also-a-plugin.md) - 2022-11-21
* [Scraping Reddit and writing data to the Datasette write API](datasette/reddit-datasette-write.md) - 2023-03-13
* [Interactive row selection prototype with Datasette](datasette/row-selection-prototype.md) - 2023-03-30
* [Exploring Baseline with Datasette Lite](datasette/baseline.md) - 2023-05-12
* [Syntax highlighted code examples in Datasette](datasette/syntax-highlighted-code-examples.md) - 2023-07-01
* [Using pytest-httpx to run intercepted requests through an in-memory Datasette instance](datasette/pytest-httpx-datasette.md) - 2023-07-24
* [Remember to commit when using datasette.execute_write_fn()](datasette/remember-to-commit.md) - 2023-08-31
* [Running Datasette on Hugging Face Spaces](datasette/hugging-face-spaces.md) - 2023-09-08
* [Writing Playwright tests for a Datasette Plugin](datasette/playwright-tests-datasette-plugin.md) - 2024-01-08
* [Using Parseable with Datasette for OpenTelemetry traces](datasette/datasette-parseable-opentelemetry.md) - 2026-10-06

## jupyter

* [Embedding JavaScript in a Jupyter notebook](jupyter/javascript-in-a-jupyter-notebook.md) - 2021-01-22
* [Running jupyterlab via uv tool install](jupyter/jupyterlab-uv-tool-install.md) - 2025-03-08

## cookiecutter

* [Testing cookiecutter templates with pytest](cookiecutter/pytest-for-cookiecutter.md) - 2021-01-27
* [Conditionally creating directories in cookiecutter](cookiecutter/conditionally-creating-directories.md) - 2021-01-27

## gis

* [Downloading MapZen elevation tiles](gis/mapzen-elevation-tiles.md) - 2021-02-04
* [Natural Earth in SpatiaLite and Datasette](gis/natural-earth-in-spatialite-and-datasette.md) - 2022-03-04
* [Using SQL with GDAL](gis/gdal-sql.md) - 2023-03-09
* [Serving a custom vector web map using PMTiles and maplibre-gl](gis/pmtiles.md) - 2023-10-23

## sphinx

* [Using sphinx.ext.extlinks for issue links](sphinx/sphinx-ext-extlinks.md) - 2021-02-17
* [Adding Sphinx autodoc to a project, and configuring Read The Docs to build it](sphinx/sphinx-autodoc.md) - 2021-08-10
* [Format code examples in documentation with blacken-docs](sphinx/blacken-docs.md) - 2022-04-24
* [literalinclude with markers for showing code in documentation](sphinx/literalinclude-with-markers.md) - 2024-01-10

## postgresql

* [Show the SQL schema for a PostgreSQL database](postgresql/show-schema.md) - 2021-02-23
* [Granting a PostgreSQL user read-only access to some tables](postgresql/read-only-postgresql-user.md) - 2021-02-26
* [Closest locations to a point](postgresql/closest-locations-to-a-point.md) - 2021-03-22
* [Using unnest() to use a comma-separated string as the input to an IN query](postgresql/unnest-csv.md) - 2021-04-10
* [Using json_extract_path in PostgreSQL](postgresql/json-extract-path.md) - 2021-04-13
* [Constructing GeoJSON in PostgreSQL](postgresql/constructing-geojson-in-postgresql.md) - 2021-04-24
* [Upgrade Postgres.app on macOS](postgresql/upgrade-postgres-app.md) - 2024-06-15

## mediawiki

* [How to run MediaWiki with SQLite on a macOS laptop](mediawiki/mediawiki-sqlite-macos.md) - 2021-03-06

## azure

* [Writing an Azure Function that serves all traffic to a subdomain](azure/all-traffic-to-subdomain.md) - 2021-03-27

## vscode

* [Language-specific indentation settings in VS Code](vscode/language-specific-indentation-settings.md) - 2021-04-04
* [Search and replace with regular expressions in VS Code](vscode/vs-code-regular-expressions.md) - 2021-08-02

## wikipedia

* [The Wikipedia page stats API](wikipedia/page-stats-api.md) - 2021-05-13

## vega

* [Vega-Lite bar charts in the same order as the data](vega/bar-chart-ordering.md) - 2021-05-15

## spatialite

* [KNN queries with SpatiaLite](spatialite/knn.md) - 2021-05-16
* [Creating a minimal SpatiaLite database with Python](spatialite/minimal-spatialite-database-in-python.md) - 2021-12-17
* [GUnion to combine geometries in SpatiaLite](spatialite/gunion-to-combine-geometries.md) - 2022-04-12
* [Viewing GeoPackage data with SpatiaLite and Datasette](spatialite/viewing-geopackage-data-with-spatialite-and-datasette.md) - 2022-12-11

## sql

* [Finding duplicate records by matching name and nearby distance](sql/finding-dupes-by-name-and-distance.md) - 2021-05-19
* [Building a Markdown summary of Django group permissions](sql/django-group-permissions-markdown.md) - 2021-06-03
* [Cumulative total over time in SQL](sql/cumulative-total-over-time.md) - 2021-09-13
* [Using recursive CTEs to explore hierarchical Twitter threads](sql/recursive-cte-twitter-threads.md) - 2023-01-30
* [Consecutive groups in SQL using window functions](sql/consecutive-groups.md) - 2023-06-08

## amplitude

* [Exporting Amplitude events to SQLite](amplitude/export-events-to-datasette.md) - 2021-06-06

## vim

* [Mouse support in vim](vim/mouse-support-in-vim.md) - 2021-06-19

## reddit

* [Scraping Reddit via their JSON API](reddit/scraping-reddit-json.md) - 2021-06-21

## nginx

* [Using nginx to proxy to a Unix domain socket](nginx/proxy-domain-sockets.md) - 2021-07-10

## tesseract

* [Using the tesseract CLI tool](tesseract/tesseract-cli.md) - 2021-07-18

## imagemagick

* [Set a GIF to loop using ImageMagick](imagemagick/set-a-gif-to-loop.md) - 2021-08-03
* [Compressing an animated GIF with gifsicle or ImageMagick mogrify](imagemagick/compress-animated-gif.md) - 2021-08-05

## observable-plot

* [Histogram with tooltips in Observable Plot](observable-plot/histogram-with-tooltips.md) - 2021-08-21
* [Wider tooltip areas for Observable Plot](observable-plot/wider-tooltip-areas.md) - 2022-11-21

## purpleair

* [Calculating the AQI based on the Purple Air API for a sensor](purpleair/purple-air-aqi.md) - 2021-08-31

## electron

* [Using the Chrome DevTools console as a REPL for an Electron app](electron/electron-debugger-console.md) - 2021-08-31
* [Open external links in an Electron app using the system browser](electron/electron-external-links-system-browser.md) - 2021-09-02
* [Signing and notarizing an Electron app for distribution using GitHub Actions](electron/sign-notarize-electron-macos.md) - 2021-09-08
* [Bundling Python inside an Electron app](electron/python-inside-electron.md) - 2021-09-08
* [Configuring auto-update for an Electron app](electron/electrion-auto-update.md) - 2021-09-13
* [Testing Electron apps with Playwright and GitHub Actions](electron/testing-electron-playwright.md) - 2022-07-13

## googlecloud

* [Publishing to a public Google Cloud bucket with gsutil](googlecloud/gsutil-bucket.md) - 2021-09-20
* [Google OAuth for a CLI application](googlecloud/google-oauth-cli-application.md) - 2022-02-16
* [Recursively fetching metadata for all files in a Google Drive folder](googlecloud/recursive-fetch-google-drive.md) - 2022-02-16
* [Analyzing Google Cloud spend with Datasette](googlecloud/google-cloud-spend-datasette.md) - 2022-08-16
* [Workaround for google-github-actions/setup-gcloud errors](googlecloud/gcloud-error-workaround.md) - 2022-12-01
* [Reading thermometer temperatures over time from a video](googlecloud/video-frame-ocr.md) - 2023-04-02

## git

* [Removing a git commit and force pushing to remove it from history](git/remove-commit-and-force-push.md) - 2021-10-22
* [Rewriting a repo to contain the history of just specific files](git/rewrite-repo-specific-files.md) - 2022-03-22
* [git bisect](git/git-bisect.md) - 2022-10-29
* [How to create a tarball of a git repository using "git archive"](git/git-archive.md) - 2022-11-15
* [Rewriting a Git repo to remove secrets from the history](git/rewrite-repo-remove-secrets.md) - 2023-01-24
* [Using git-filter-repo to set commit dates to author dates](git/git-filter-repo.md) - 2023-07-10
* [Back-dating Git commits based on file modification dates](git/backdate-git-commits.md) - 2024-08-01
* [Calculating the size of all LFS files in a repo](git/size-of-lfs-files.md) - 2024-12-25

## web-components

* [Understanding Kristofer Joseph's Single File Web Component](web-components/understanding-single-file-web-component.md) - 2021-10-27

## kubernetes

* [Basic Datasette in Kubernetes](kubernetes/basic-datasette-in-kubernetes.md) - 2021-11-05
* [kubectl proxy](kubernetes/kubectl-proxy.md) - 2021-12-28

## deno

* [Annotated code for a demo of WebSocket chat in Deno Deploy](deno/annotated-deno-deploy-demo.md) - 2021-11-06
* [Deno KV](deno/deno-kv.md) - 2023-04-28
* [Running Python code in a Pyodide sandbox via Deno](deno/pyodide-sandbox.md) - 2023-05-10

## fly

* [Assigning a custom subdomain to a Fly app](fly/custom-subdomain-fly.md) - 2021-11-20
* [Using the undocumented Fly GraphQL API](fly/undocumented-graphql-api.md) - 2022-01-21
* [Using the Fly Docker registry](fly/fly-docker-registry.md) - 2022-05-21
* [Writing Fly logs to S3](fly/fly-logs-to-s3.md) - 2022-05-25
* [Wildcard DNS and SSL on Fly](fly/wildcard-dns-ssl.md) - 2022-05-25
* [Deploying a redbean app to Fly](fly/redbean-on-fly.md) - 2022-07-24
* [How to scp files to and from Fly](fly/scp.md) - 2022-09-02
* [Configuring Django SQL Dashboard for Fly PostgreSQL](fly/django-sql-dashboard.md) - 2023-08-21
* [Deploying the CLIP embedding model on Fly](fly/clip-on-fly.md) - 2023-10-18
* [Running Varnish on Fly](fly/varnish-on-fly.md) - 2024-01-08

## caddy

* [Pausing traffic and retrying in Caddy](caddy/pause-retry-traffic.md) - 2021-11-24

## npm

* [Publishing a Web Component to npm](npm/publish-web-component.md) - 2021-11-28
* [Annotated package.json for idb-keyval](npm/annotated-package-json.md) - 2022-02-10
* [Upgrading packages with npm](npm/upgrading-packages.md) - 2022-07-13
* [Running self-hosted QuickJS in a browser](npm/self-hosted-quickjs.md) - 2024-03-20
* [Running Prettier against Django or Jinja templates](npm/prettier-django.md) - 2024-06-19
* [Publishing a simple client-side JavaScript package to npm with GitHub Actions](npm/npm-publish-github-actions.md) - 2024-12-07

## pluggy

* [Registering the same Pluggy hook multiple times in a single file](pluggy/multiple-hooks-same-file.md) - 2021-12-16

## cloudflare

* [Adding a robots.txt using Cloudflare workers](cloudflare/robots-txt-cloudflare-workers.md) - 2021-12-21
* [How to get Cloudflare to cache HTML](cloudflare/cloudflare-cache-html.md) - 2024-01-08
* [Redirecting a whole domain with Cloudflare](cloudflare/redirect-whole-domain.md) - 2024-03-15
* [Cloudflare redirect rules with dynamic expressions](cloudflare/redirect-rules.md) - 2024-05-29
* [Setting cache-control: max-age=31536000 with a Cloudflare Transform Rule](cloudflare/cache-control-transform-rule.md) - 2024-10-23
* [GitHub OAuth for a static site using Cloudflare Workers](cloudflare/workers-github-oauth.md) - 2024-11-28
* [Redirecting a domain using Cloudflare Pages](cloudflare/domain-redirect-with-pages.md) - 2025-05-28
* [Rate limiting by IP using Cloudflare's rate limiting rules](cloudflare/rate-limiting.md) - 2025-07-03
* [Cloudflare response header transform rules](cloudflare/response-header-transform-rule.md) - 2026-01-23
* [Cloudflare CAPTCHA on at least one ampersand](cloudflare/captcha-on-at-least-one-ampersand.md) - 2026-06-15

## webauthn

* [WebAuthn browser support](webauthn/webauthn-browser-support.md) - 2021-12-29

## pixelmator

* [Pixel editing a favicon with Pixelmator](pixelmator/pixel-editing-favicon.md) - 2022-01-20

## graphql

* [get-graphql-schema](graphql/get-graphql-schema.md) - 2022-02-01
* [Using curl to run GraphQL queries from the command line](graphql/graphql-with-curl.md) - 2022-02-21
* [GraphQL fragments](graphql/graphql-fragments.md) - 2022-09-30

## google-sheets

* [Concatenating strings and newlines in Google Sheets](google-sheets/concatenate.md) - 2022-03-15
* [SQL functions in Google Sheets to fetch data from Datasette](google-sheets/datasette-sql.md) - 2026-04-19

## twitter

* [Exporting and editing a Twitter Spaces recording](twitter/export-edit-twitter-spaces.md) - 2022-03-23
* [How to get credentials for a new Twitter bot](twitter/credentials-twitter-bot.md) - 2022-04-17
* [Loading Twitter Birdwatch into SQLite for analysis with Datasette](twitter/birdwatch-sqlite.md) - 2022-09-03
* [Collecting replies to tweets using JavaScript](twitter/collecting-replies.md) - 2024-10-08

## shot-scraper

* [Extracting web page content using Readability.js and shot-scraper](shot-scraper/readability.md) - 2022-03-24
* [shot-scraper for a subset of table columns](shot-scraper/subset-of-table-columns.md) - 2022-10-14
* [Scraping the Sky News Westminster Accounts, a Flourish application](shot-scraper/scraping-flourish.md) - 2023-01-10
* [Social media cards generated with shot-scraper](shot-scraper/social-media-cards.md) - 2023-04-29
* [axe-core and shot-scraper for accessibility audits](shot-scraper/axe-core.md) - 2023-07-30

## auth0

* [Simplest possible OAuth authentication with Auth0](auth0/oauth-with-auth0.md) - 2022-03-26
* [Logging users out of Auth0](auth0/auth0-logout.md) - 2022-04-03

## webassembly

* [Compiling to WASM with llvm on macOS](webassembly/compile-to-wasm-llvm-macos.md) - 2022-03-28
* [Run Python code in a WebAssembly sandbox](webassembly/python-in-a-wasm-sandbox.md) - 2023-02-02

## service-workers

* [Intercepting fetch in a service worker](service-workers/intercept-fetch.md) - 2022-04-30

## networking

* [Making HTTP calls using IPv6](networking/http-ipv6.md) - 2022-06-08
* [Running Ethernet over existing coaxial cable](networking/ethernet-over-coaxial-cable.md) - 2024-02-12

## gpt3

* [Using GPT-3 to figure out jq recipes](gpt3/jq.md) - 2022-08-10
* [Guessing Amazon image URLs using GitHub Copilot](gpt3/guessing-amazon-urls.md) - 2022-10-15
* [Generating OpenAPI specifications using GPT-3](gpt3/open-api.md) - 2022-11-13
* [Writing tests with Copilot](gpt3/writing-test-with-copilot.md) - 2022-11-14
* [Reformatting text with Copilot](gpt3/reformatting-text-with-copilot.md) - 2022-12-09
* [A simple Python wrapper for the ChatGPT API](gpt3/chatgpt-api.md) - 2023-03-02
* [Using ChatGPT to write AppleScript](gpt3/chatgpt-applescript.md) - 2023-03-08
* [Using the ChatGPT streaming API from Python](gpt3/python-chatgpt-streaming-api.md) - 2023-04-01
* [GPT-4 for API design research](gpt3/gpt4-api-design.md) - 2023-04-06
* [Using ChatGPT Browse to name a Python package](gpt3/picking-python-project-name-chatgpt.md) - 2023-06-18
* [Using OpenAI functions and their Python library for data extraction](gpt3/openai-python-functions-data-extraction.md) - 2023-07-09

## quarto

* [Trying out Quarto on macOS](quarto/trying-out-quarto.md) - 2022-08-18

## duckdb

* [Using DuckDB in Python to access Parquet data](duckdb/parquet.md) - 2022-09-16
* [Use DuckDB to convert parquet to JSON and then open it in Datasette Lite](duckdb/parquet-to-json.md) - 2023-03-21
* [Summing columns in remote Parquet files using DuckDB](duckdb/remote-parquet.md) - 2023-11-14

## awslambda

* [Deploying Python web apps as AWS Lambda functions](awslambda/asgi-mangum.md) - 2022-09-18

## cocktails

* [Whisky sour](cocktails/whisky-sour.md) - 2022-09-25
* [Tommy's Margarita](cocktails/tommys-margarita.md) - 2022-10-02
* [Pisco sour](cocktails/pisco-sour.md) - 2022-10-08

## html

* [HTML video that loads when the user clicks play](html/video-preload-none.md) - 2022-09-29
* [HTML datalist](html/datalist.md) - 2022-11-14
* [Lazy loading images in HTML](html/lazy-loading-images.md) - 2022-11-26
* [Scroll to text fragments](html/scroll-to-text.md) - 2023-08-08
* [HTML video with subtitles](html/video-with-subtitles.md) - 2024-07-31

## mastodon

* [Getting Mastodon running on a custom domain](mastodon/custom-domain-mastodon.md) - 2022-11-02
* [Export a Mastodon timeline to SQLite](mastodon/export-timeline-to-sqlite.md) - 2022-11-04
* [Verifying your GitHub profile on Mastodon](mastodon/verifying-github-on-mastodon.md) - 2022-11-16
* [Building Mastodon bots with GitHub Actions and toot](mastodon/mastodon-bots-github-actions.md) - 2023-02-02

## json

* [JSON Pointer](json/json-pointer.md) - 2022-11-14
* [Processing a stream of chunks of JSON with ijson](json/ijson-stream.md) - 2023-08-15
* [Streaming output of an indented JSON array](json/streaming-indented-json-array.md) - 2023-08-29

## clickhouse

* [Querying the GitHub archive with the ClickHouse playground](clickhouse/github-explorer.md) - 2022-12-31
* [Reviewing your history of public GitHub repositories using ClickHouse](clickhouse/github-public-history.md) - 2024-03-20

## cooking

* [Breakfast tacos with eggs, vegetarian sausages and avocado sauce](cooking/breakfast-tacos.md) - 2023-01-02

## llms

* [Running nanoGPT on a MacBook M2 to generate terrible Shakespeare](llms/nanogpt-shakespeare-m2.md) - 2023-02-01
* [Training nanoGPT entirely on content from my blog](llms/training-nanogpt-on-my-blog.md) - 2023-02-09
* [Running LLaMA 7B and 13B on a 64GB M2 MacBook Pro with llama.cpp](llms/llama-7b-m2.md) - 2023-03-10
* [A simple Python implementation of the ReAct pattern for LLMs](llms/python-react-pattern.md) - 2023-03-17
* [Running Dolly 2.0 on Paperspace](llms/dolly-2.md) - 2023-04-12
* [Expanding ChatGPT Code Interpreter with Python packages, Deno and Lua](llms/code-interpreter-expansions.md) - 2023-04-30
* [mlc-chat - RedPajama-INCITE-Chat-3B on macOS](llms/mlc-chat-redpajama.md) - 2023-05-22
* [Running OpenAI's large context models using llm](llms/larger-context-openai-models-llm.md) - 2023-06-13
* [Storing and serving related documents with openai-to-sqlite and embeddings](llms/openai-embeddings-related-content.md) - 2023-08-14
* [Embedding paragraphs from my blog with E5-large-v2](llms/embed-paragraphs.md) - 2023-09-08
* [Summarizing Hacker News discussion themes with Claude and LLM](llms/claude-hacker-news-themes.md) - 2023-09-09
* [Using llama-cpp-python grammars to generate JSON](llms/llama-cpp-python-grammars.md) - 2023-09-12
* [Exploring ColBERT with RAGatouille](llms/colbert-ragatouille.md) - 2024-01-27
* [Piping from rg to llm to answer questions about code](llms/rg-pipe-llm-trick.md) - 2024-02-11
* [How streaming LLM APIs work](llms/streaming-llm-apis.md) - 2024-09-21
* [Running prompts against images, PDFs, audio and video with Google Gemini](llms/prompt-gemini.md) - 2024-10-23
* [Generating documentation from tests using files-to-prompt and LLM](llms/docs-from-tests.md) - 2024-11-05
* [Named Entity Resolution with dslim/distilbert-NER](llms/bert-ner.md) - 2024-12-23
* [Running a gpt-oss eval suite against LM Studio on a Mac](llms/gpt-oss-evals.md) - 2025-08-16
* [Exploring OpenAI's deep research API model o4-mini-deep-research](llms/o4-mini-deep-research.md) - 2025-10-18
* [Using Codex CLI with gpt-oss:120b on an NVIDIA DGX Spark via Tailscale](llms/codex-spark-gpt-oss.md) - 2025-11-06
* [Running OpenClaw in Docker](llms/openclaw-docker.md) - 2026-02-01
* [Using LLM in the shebang line of a script](llms/llm-shebang.md) - 2026-05-11
* [Setting a custom price for a model in AgentsView](llms/agentsview-custom-model-price.md) - 2026-06-09
* [Adding a custom MCP server to Claude and ChatGPT](llms/mcp-in-claude-and-chatgpt.md) - 2026-07-28
* [Using Blender with coding agents on macOS](llms/blender-coding-agents-macos.md) - 2026-09-05

## ab

* [Avoiding "length" errors in Apache Bench with the -l option](ab/apache-bench-length-errors.md) - 2023-02-08

## hacker-news

* [How to read Hacker News threads with most recent comments first](hacker-news/recent-comments.md) - 2023-03-12

## observable

* [Using jq in an Observable notebook](observable/jq-in-observable.md) - 2023-03-25

## midjourney

* [Creating desktop backgrounds using Midjourney](midjourney/desktop-backgrounds.md) - 2023-04-10

## exif

* [Interpreting photo orientation and locations in EXIF data](exif/orientation-and-location.md) - 2023-04-22

## misc

* [hexdump and hexdump -C](misc/hexdump.md) - 2023-05-22
* [Cloning my voice with ElevenLabs](misc/voice-cloning.md) - 2023-11-15

## http

* [Testing the Access-Control-Max-Age CORS header](http/testing-cors-max-age.md) - 2023-05-25

## discord

* [A Discord bot to expand issue links to a private GitHub repository](discord/discord-github-issues-bot.md) - 2023-06-29

## yaml

* [Auto-formatting YAML files with yamlfmt](yaml/yamlfmt.md) - 2023-07-13

## overture-maps

* [Exploring the Overture Maps places data using DuckDB, sqlite-utils and Datasette](overture-maps/overture-maps-parquet.md) - 2023-07-27

## cosmopolitan

* [Catching up with the Cosmopolitan ecosystem](cosmopolitan/ecosystem.md) - 2023-08-10

## google

* [Limited JSON API for Google searches using Programmable Search Engine](google/json-api-programmable-search-engine.md) - 2023-09-16
* [Generating URLs to a Gmail compose window](google/gmail-compose-url.md) - 2024-03-12

## machinelearning

* [Trying out the facebook/musicgen-small sound generation model](machinelearning/musicgen.md) - 2023-09-23

## css

* [Understanding the CSS auto-resizing textarea trick](css/resizing-textarea.md) - 2023-09-30
* [A simple two column CSS grid](css/simple-two-column-grid.md) - 2023-10-26
* [Styling an HTML dialog modal to take the full height of the viewport](css/dialog-full-height.md) - 2025-03-14

## pyodide

* [Cryptography in Pyodide](pyodide/cryptography-in-pyodide.md) - 2023-11-26

## playwright

* [Using expect() to wait for a selector to match multiple items](playwright/expect-selector-count.md) - 2024-01-13
* [Testing HTML tables with Playwright Python](playwright/testing-tables.md) - 2024-09-03

## httpx

* [Logging OpenAI API requests and responses using HTTPX](httpx/openai-log-requests-responses.md) - 2024-01-26

## valtown

* [Running a scheduled function on Val Town to import Atom feeds into Datasette Cloud](valtown/scheduled.md) - 2024-02-20

## chrome

* [Google Chrome --headless mode](chrome/headless.md) - 2024-03-24

## go

* [Installing tools written in Go](go/installing-tools.md) - 2024-03-25

## ham-radio

* [How I studied for my Ham radio general exam](ham-radio/general.md) - 2024-05-11

## ios

* [Listen to a web page in Mobile Safari](ios/listen-to-page.md) - 2024-05-21

## youtube

* [Livestreaming a community election event on YouTube](youtube/livestreaming.md) - 2024-10-09
* [Error 153 Video player configuration error on YouTube embeds](youtube/fixing-153-embed.md) - 2025-09-30

## hugo

* [The most basic possible Hugo site](hugo/basic.md) - 2024-10-22

## uv

* [Using uv to develop Python command-line applications](uv/uv-cli-apps.md) - 2024-10-23
* [Running pytest against a specific Python version with uv run](uv/pytest-uv.md) - 2025-02-04
* [Testing different Python versions with uv with-editable and uv-test](uv/uv-tests.md) - 2025-10-08
* [Dependency groups and uv run](uv/dependency-groups.md) - 2025-12-02

## tiktok

* [Downloading every video for a TikTok account](tiktok/download-all-videos.md) - 2025-01-18

## claude-code

* [Using Playwright MCP with Claude Code](claude-code/playwright-mcp-claude-code.md) - 2025-07-01
* [Previewing Claude Code for web branches with GitHub Pages](claude-code/preview-github-pages.md) - 2026-01-22

## neon

* [Taking Neon I at the Crucible](neon/neon-1.md) - 2026-01-11
<!-- index ends -->
