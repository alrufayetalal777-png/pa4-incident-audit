# PA4 Pipeline Incident Audit
Name: Talal Alrufaye
Student: 101344712
Seed: 14

## Fault 1: Incorrect device parsing
Symptom: The parse_line test returned up instead of the device name.
Cause: The device field was using parts[2], which contains the state.
Fix: Changed the device field to parts[1] in linkwatch.py.
Prevent: Run unit tests that check each field returned by the parser.

## Fault 2: Log comments are not skipped
Symptom: Four tests failed because the parser tried to convert the word state into a float.
Cause: The read_log function skipped empty lines but did not skip comments starting with #.
Fix: Added line.startswith("#") to the condition in linkwatch.py.
Prevent: Include log files with comments and empty lines in unit tests.

## Fault 3: Incorrect Docker port
Symptom: The Dockerfile exposes port 8080 instead of the application port 8814.
Cause: The EXPOSE instruction does not match the port used by the service.
Fix: Changed EXPOSE 8080 to EXPOSE 8814 in Dockerfile.
Prevent: Check the Dockerfile port against the application configuration before building the image.

## Fault 4: Invalid Docker Compose ports format
Symptom: The ports setting is written as a single string.
Cause: Docker Compose expects a list of port mappings.
Fix: Changed the ports setting into a YAML list in compose.yaml.
Prevent: Validate the Compose configuration using docker compose config.

## Fault 5: Docker image built before testing
Symptom: Jenkins builds the Docker image before running the Python tests.
Cause: The Build image stage is placed before the Test stage.
Fix: Moved the Test stage before the Build image stage in Jenkinsfile.
Prevent: Review pipeline stage order so that only tested code is packaged.

## Fault 6: Incorrect Python matrix reference
Symptom: The Python setup step references matrix.python, which is not defined.
Cause: The matrix variable is named python-version instead of python.
Fix: Changed the reference to matrix.python-version in ci.yml.
Prevent: Check that workflow expressions match the declared matrix variable names.

## Fault 7: Undefined Ansible folder variable
Symptom: The folder creation task references an undefined variable called app_folder.
Cause: The variables file defines app_dir instead of app_folder.
Fix: Replaced app_folder with app_dir in ansible/site.yml.
Prevent: Check playbook variable references against the group variables file.

## Fault 8: Ansible handler name mismatch
Symptom: Tasks notify a handler named Restart linkwatch, but the handler uses different capitalization.
Cause: Ansible handler names must match the notification names.
Fix: Renamed the handler to Restart linkwatch in ansible/site.yml.
Prevent: Use consistent handler names and review notification references.

## Optional
R1: The HTTP service used the wrong hostname bytown-web. I changed it to bytown-web-14 so it matches the defined Nagios host.
R2: Event 9 used the incorrect index name bytown-event. I changed it to bytown-events so all events are stored in the same index.
