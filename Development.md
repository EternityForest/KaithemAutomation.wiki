# Dev Info

## VSCode Dev
dev_run.py can be your entry point for debug. If you get weird errors, check your debug launch config and
make sure it's not overriding the interpreter, because then you would be running outside the virtualenv.


## Dependencies for devs

To update dependencies, run `make dev-update-dependencies`.

This installs `direct_dependencies.txt` in the project folder .isolated_venv, uses that to build
a new `requirements_frozen.txt`, and installs that into the main .venv.

The reason we do this is so that we always have a non `system-site-packages` venv to test in,
but also to let you manually play around in the .venv.

Should you want to clean things or start over, it's best to just burn it to the ground and delete the virtualenvs.


To run inside the isolated virtualenv, deactivate the current virtualenv and run `make dev-run-isolated` 

## Tests
The new unit tests initiative uses pytest.  Use the test_run.py file if you want to run them in the debugger.