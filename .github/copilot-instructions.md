# Workflow

The environment variable `DEPS_IMAGE` contains the Docker image with all dependencies pre-installed.
**All project code and tests MUST run inside this container:**

```bash
docker run --rm -v "$(pwd):/repo" -w /repo "$DEPS_IMAGE" python3 -m pytest tests/test_cli.py::test_cli_accept_hooks[--output-dir---accept-hooks=ask-no-False] tests/test_cli.py::test_cli_accept_hooks[--output-dir---accept-hooks=ask-yes-True] tests/test_cli.py::test_cli_accept_hooks[--output-dir---accept-hooks=no-None-False] tests/test_cli.py::test_cli_accept_hooks[--output-dir---accept-hooks=yes-None-True] tests/test_cli.py::test_cli_accept_hooks[-o---accept-hooks=ask-no-False] tests/test_cli.py::test_cli_accept_hooks[-o---accept-hooks=ask-yes-True] tests/test_cli.py::test_cli_accept_hooks[-o---accept-hooks=no-None-False] tests/test_cli.py::test_cli_accept_hooks[-o---accept-hooks=yes-None-True] tests/test_cli.py::test_cli_exit_on_noinput_and_replay tests/test_cli.py::test_cli_output_dir[--output-dir] tests/test_cli.py::test_cli_output_dir[-o] tests/test_cli.py::test_cli_replay tests/test_cli.py::test_cli_replay_file tests/test_cli.py::test_cli_replay_generated tests/test_cli.py::test_default_user_config tests/test_cli.py::test_default_user_config_overwrite tests/test_cli.py::test_run_cookiecutter_on_overwrite_if_exists_and_replay[--overwrite-if-exists] tests/test_cli.py::test_run_cookiecutter_on_overwrite_if_exists_and_replay[-f] tests/test_cli.py::test_user_config -xvs
```

Do NOT `pip install` on the host — the container already has everything.
Make sure all tests passed after making changes.
