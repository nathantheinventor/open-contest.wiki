# Introduction
A runner in OpenContest is a simple Docker image that compiles and runs code submissions for a given language. When run by Docker, the runner is passed the following directory structure:
```
/source/
    code.[extension]
    in0.txt
    in1.txt
    ...
    out/
```

The runner will also be passed the following arguments:
* *num_tests* The number of test cases to run. This will match the number of input files.
* *time_limit* The time limit in seconds. The runner should print the string `TLE` and exit if compilation and code running takes longer than this time limit.

The runner creates output files in the `/source/out/` folder, with the following names:
```
compile_out.txt     # Compiler output to stdout
compile_error.txt   # Compiler output to stderr
out0.txt            # stdout output for the 0th test case
err0.txt            # stderr output for the 0th test case
result0.txt         # result string for the 0th test case. Can be "ok" or "runtime_error"
out1.txt
...
```

The runner should print output to stdout depending on the results of the run. This can be
* `ok` The run completed within the time limit and with correct compilation
* `TLE` The run did not complete within the time limit
* `compile_error` Compilation (or its equivalent) failed

**Note:** for a runner to work correctly in OpenContest, it must run a language supported by the Ace code editor. Check for the language under [Ace's supported languages](https://github.com/ajaxorg/ace/tree/master/lib/ace/mode).

# How to Write the Runner Itself


# How to Include the Runner in OpenContest
For the runner to be included correctly in OpenContest, you must edit the list of supported languages in multiple places:
* `src/main/serve/examples/` Each supported language must have an example code file that takes as input an integer  `n` and prints all the integers from 0 to `n`. The purpose of this example is to show end users how to do input, output, and basic looping in the chosen language. Below is a Python 3 example:
```python3
n = int(input())
for i in range(n):
    print(i)
```
* `src/main/serve/languages.json` This file contains a list of languages with the following details:
  - *code*: The code name of the language, as used in the Docker tag `open-contest-[code]-runner`
  - *name*: The display name of the language, such as `Visual Basic`
  - *example*: The file name of the example code file
  - *aceName*: The name of the Ace editor for this language as shown in [Ace's language list](https://github.com/ajaxorg/ace/tree/master/lib/ace/mode)
* `src/main/web/submit.py` Around line 20 is a dictionary from language codes to their file extensions
* `src/main/Dockerfile` At the top of the Dockerfile is a list of runners that must be imported. This allows the user to install the runners at the same time as the main server to save time.