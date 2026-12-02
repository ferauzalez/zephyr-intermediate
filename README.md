# Lesson 8 homework
## Task 0
Here I pasted the output (I use WSL):
```bash
(.venv) ferna@Fernando:~/zephyr-intermediate$ west twister -T tests/temp_alarm -p native_sim
Renaming previous output directory to /home/ferna/zephyr-intermediate/twister-out.2
INFO    - Using Ninja..
INFO    - Zephyr version: v4.4.0
INFO    - Using 'zephyr/gnu' toolchain variant.
INFO    - Building initial testsuite list...
INFO    - Built testsuite list in 0.01 seconds
INFO    - Writing JSON report /home/ferna/zephyr-intermediate/twister-out/testplan.json
INFO    - JOBS: 16
INFO    - Adding tasks to the queue...
INFO    - Added initial list of jobs to queue
INFO    - Total complete:    2/   2  100%  built (not run):    0, filtered:    0, failed:    0, error:    0
INFO    - 2 test scenarios (2 configurations) selected, 0 configurations filtered (0 by static filter, 0 at runtime).
INFO    - 2 of 2 executed test configurations passed (100.00%), 0 built (not run), 0 failed, 0 errored, with no warnings in 24.88 seconds.
INFO    - 2 of 2 executed test cases passed (100.00%) on 1 out of total 1473 platforms (0.07%).
INFO    - 24 selected test cases not executed: 24 skipped.
INFO    - 2 test configurations executed on platforms, 0 test configurations were only built.
INFO    - Saving reports...
INFO    - Writing JSON report /home/ferna/zephyr-intermediate/twister-out/twister.json
INFO    - Writing xunit report /home/ferna/zephyr-intermediate/twister-out/twister.xml...
INFO    - Writing xunit report /home/ferna/zephyr-intermediate/twister-out/twister_report.xml...
INFO    - Run completed
(.venv) ferna@Fernando:~/zephyr-intermediate$
```

## Task 1

I got the following output when I ran ` west twister -T tests/temp_alarm -p native_sim`. The output I taken of `handler.log` under the path `"\\wsl.localhost\Debian\home\ferna\zephyr-intermediate\twister-out\native_sim_native\host_gnu\zephyr-intermediate\tests\temp_alarm\homework.unit.temp_alarm.ordered"`

```bash
------ TESTSUITE SUMMARY START ------

SUITE PASS - 100.00% [temp_alarm_check]: pass = 3, fail = 0, skip = 0, total = 3 duration = 0.000 seconds
 - PASS - [temp_alarm_check.test_above_threshold] duration = 0.000 seconds
 - PASS - [temp_alarm_check.test_at_threshold] duration = 0.000 seconds
 - PASS - [temp_alarm_check.test_below_threshold] duration = 0.000 seconds

SUITE PASS - 100.00% [temp_alarm_get_status]: pass = 1, fail = 0, skip = 0, total = 1 duration = 0.000 seconds
 - PASS - [temp_alarm_get_status.test_status_after_init] duration = 0.000 seconds

SUITE SKIP -   0.00% [temp_alarm_invalid_input]: pass = 0, fail = 0, skip = 4, total = 4 duration = 0.000 seconds
 - SKIP - [temp_alarm_invalid_input.test_get_status_null] duration = 0.000 seconds
 - SKIP - [temp_alarm_invalid_input.test_init_threshold_out_of_range] duration = 0.000 seconds
 - SKIP - [temp_alarm_invalid_input.test_init_without_device] duration = 0.000 seconds
 - SKIP - [temp_alarm_invalid_input.test_set_threshold_out_of_range] duration = 0.000 seconds

SUITE PASS - 100.00% [temp_alarm_reset]: pass = 1, fail = 0, skip = 0, total = 1 duration = 0.000 seconds
 - PASS - [temp_alarm_reset.test_reset_clears_state] duration = 0.000 seconds

SUITE SKIP -   0.00% [temp_alarm_sensor_errors]: pass = 0, fail = 0, skip = 3, total = 3 duration = 0.000 seconds
 - SKIP - [temp_alarm_sensor_errors.test_channel_get_error_propagates] duration = 0.000 seconds
 - SKIP - [temp_alarm_sensor_errors.test_fail_then_recover] duration = 0.000 seconds
 - SKIP - [temp_alarm_sensor_errors.test_fetch_error_propagates] duration = 0.000 seconds

SUITE PASS - 100.00% [temp_alarm_threshold]: pass = 1, fail = 0, skip = 0, total = 1 duration = 0.000 seconds
 - PASS - [temp_alarm_threshold.test_new_threshold_clears_alarm] duration = 0.000 seconds

------ TESTSUITE SUMMARY END ------
```
