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
* *time_limit* The time limit in seconds. The runner should print the string `TLE` and exit if compiling and running the code takes longer than this time limit.

The runner creates output files in the `/source/out/` folder, with the following names:
```
/source/out/
    compile_out.txt     # Compiler output to stdout
    compile_error.txt   # Compiler output to stderr
    out0.txt            # Submission output to stdout for the 0th test case
    err0.txt            # Submission output to stderr for the 0th test case
    result0.txt         # Result string for the 0th test case. Can be "ok" or "runtime_error"
    out1.txt
    err1.txt
    result1.txt
    ...
```

The runner should print output to stdout depending on the results of the run. This can be
* `ok` The run completed within the time limit and with correct compilation
* `TLE` The run did not complete within the time limit
* `compile_error` Compilation (or its equivalent) failed

**Note:** For a runner to work correctly in OpenContest, it must run a language supported by the Ace code editor. Check for the language under [Ace's supported languages](https://github.com/ajaxorg/ace/tree/master/lib/ace/mode).

# How To Write the Runner Itself
This guide assumes that you have chosen the language for which you want to write a runner and that you know how to compile and run code in that language. After determining the steps for installing the compiler in Ubuntu, compiling the code, and running the compiled code, complete the following steps to create the runner:
1. Chose a code name for your language. This name should be all alphanumeric characters and should be easily identifiable as your language. For example, C# has the code name `cs`.
2. Copy the folder for an existing runner in `src/runners/`. For example, copy the folder `src/runners/ruby` and rename the copy `src/runners/[code_name]`.

    **Note**: Do not copy either of the Python folders since their Dockerfiles cannot be easily adapted for other languages.

3. Edit `src/runners/[code_name]/Dockerfile` to install the compiler for your language. Preferably, use apt-get to install the compiler.
4. In `src/runners/[code_name]/main.py`, edit the following lines:
    - Edit line 14 to compile the code file in your language. If your language is interpreted and has this capability, use a compile flag to check syntax. For example Python offers the `pycompile` module and Ruby offers the `-c` flag.
    - Edit line 20 to run the compiled binary for your language.
5. Edit `src/runners/build.sh` to build your runner.
6. Build your runner, integrate it with OpenContest (see below), and test it.

# How To Include the Runner in OpenContest
For the runner to be included correctly in OpenContest, you must edit the list of supported languages in multiple places:
* `src/main/serve/examples/` Each supported language must have an example code file that takes as input an integer  ***n*** and prints all the integers from 0 (inclusive) to ***n*** (exclusive). The purpose of this example is to show end users how to do input, output, and basic looping in their chosen language. Below is an example in Python 3:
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
* `src/main/web/submit.py` Near line 20 is a dictionary from language codes to their file extensions
* `src/main/Dockerfile` At the top of the Dockerfile is a list of runners that must be imported. This allows the user to install the runners at the same time as the main server to save time.