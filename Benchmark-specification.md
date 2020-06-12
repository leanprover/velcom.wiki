# Benchmark repo

The benchmark repo is a git repository.
It contains an executable called `bench` in its root directory.
This executable is called the benchmark script.
The benchmark repo may contain additional files and directories.

# Benchmark script

## Executing the script
When a benchmark run is performed, the benchmark script is run.
The working directory in which the benchmark script is run is unspecified.

Its only argument is a path to the git repository it is supposed to test.
This path is either absolute or it is relative to the working directory in which the script is executed.

Example:
```bash
./bench.py ../path/to/repo/
```

## Return codes

| Return code | Explanation |
|-------------|-------------|
| 0 | No error |
| 1 | Internal script error |
| 2 | Incorrect script usage |

## Output

The script should output its results on stdout.
Nothing should be printed to stderr.
The result is encoded in JSON.

A more detailed description of the output format will be added later.