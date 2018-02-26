_Note: Careful to first make sure the `coverage` folder is deleted before these steps._

## Create a file for branch logs

Firstly, you need a file with which you can keep track of taken branches.

The following code snippet generates a file at the root of the project under the `coverage` folder.

```
# --- COVERAGE SNIPPET START ---

# Save original working directory
owd = os.getcwd()

function_name = 'get_func_args' # <-- Function name here!

path = __file__.split('.')[0].split('/')
path.append(function_name)
relative_path = []
for p in reversed(path):
    if p == 'scrapy':
        break
    else:
        relative_path.append(p)
filename = '_'.join([p for p in reversed(relative_path)])

if not os.path.exists('coverage'):
  os.makedirs('coverage')
os.chdir('coverage')

# This is the file to write to
f = open(filename, "a")

# Return to original working directory
os.chdir(owd)

# --- COVERAGE SNIPPET END ---
```

## Insert writes at branches

Say we are analyzing the following function:

```
x = 0
if condition:
    x = 2
else:
    x = 3
```

We need to log which branch is taken. You can do so by calling `f.write` on the file generated in the previous section.

```
x = 0
if condition:
    f.write('if_condition')
    x = 2
else:
    f.write('else_condition')
    x = 3
```

## Run tests

From the root of the project, run `tox tests/test_util_example.py`, where `tests/test_util_example.py` is the code that is testing your function for which you want to measure the branch coverage.