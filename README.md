# Workload Throttling Advisor

## What it is

This is a small helper for jobs that make a computer freeze, slow down, or close unexpectedly because too much work is being done at the same time.

## Download

Users can download and use this project from GitHub:

- Select **Code**, then **Download ZIP** to download it without Git; or
- use `git clone https://github.com/Slangy0-AFK/computer-crash-fix-.git` to download it with Git.

After downloading, open a terminal in the extracted project folder and follow the application or testing steps below. Python 3 is required.

## What it does

You enter an estimate of the job size. The helper recommends:

- how much work to keep waiting;
- how many tasks to run at once; and
- how large each group of work should be.

Recommended limits are capped by workload size, CPU cores, and available memory. Use `--cpu-cores`, `--memory-mb` and `--memory-per-task-mb` (default 256) to override the detected values.

The recommendations help spread out a large job so the computer is less likely to be overloaded.

The recommendations are workload estimates based on the supplied job size, CPU capacity, and memory budget. Apply them within the limits configured by the application and hardware, and monitor the workload during initial use.

## Operating model

The advisor calculates queue size, concurrency, and task-batch recommendations from workload and system inputs. Applications and schedulers apply those values through their own execution settings.

It cannot fix overheating, damaged hardware, a failing power supply, malware, or a damaged operating system. If the computer crashes when no large job is running, have it checked by a qualified technician.

## How to apply it

1. Install Python 3 on the computer running the job.
2. Open a terminal in this project folder.
3. Run the helper with the estimated job size. For example:

	```text
	python3 crash_fix.py 2048
	```

	On Windows, use `py` instead of `python3` if needed:

	```text
	py crash_fix.py 2048
	```

4. In the app or job that is causing the problem, apply the three displayed recommendations:
	- do not keep more than the suggested number of items waiting;
	- do not run more than the suggested number of tasks at once; and
	- process work in groups no larger than the suggested size.
5. Start with the recommendations. If the computer stays stable, increase the values slowly. If it becomes unstable, lower them again.

The target job or application applies the recommended values through its own scheduling controls.

Use the advisor as a workload-planning aid alongside normal hardware and operating-system diagnostics.

## How to test it as a user

### Test the helper

From the project folder, run:

```text
python3 crash_fix.py 2048
```

You should see three recommendations similar to:

```text
Keep at most 2048 items waiting
Run at most 5 tasks at once
Process work in groups of 287
```

If you see these results, the helper is working. The exact values may change only if the settings in the program are changed.

### Test the project checks

Run:

```text
python3 -m unittest -v
```

A successful test shows `OK` and reports that 8 tests ran.

### Test invalid input

Run:

```text
python3 crash_fix.py 0
```

This should show a helpful error saying that the workload must be a whole number of `1` or greater. That confirms invalid input is handled safely.

## Optional program output

To receive the recommendations in JSON format for another program, run:

```text
python3 crash_fix.py 2048 --json
```

## Integration with the AI Reliability & Operations Framework

**System role:** Workload and resource planning.

Provides queue, concurrency, and batch-size recommendations using workload size and available system capacity.

**Connection contract:** A Python adapter supplies the workload and resource inputs and returns the recommended limits as structured planning data.

The central integration guide and module inventory are maintained in the [AI Reliability & Operations Framework](https://github.com/Slangy0-AFK/AI-Reliability-Operations-Framework). Each repository retains its own source, version history, and release process.

**Runtime handoff:** The host registers a Python adapter around the workload advisor. The adapter returns queue, concurrency, and batch recommendations as structured planning data.
