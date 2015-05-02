For tutorial you will need Pyhton 2.7.X installed.

### Unitz installation

Clone the repository

```shell
sj:/Users/sudeepjathar/lab/unitz_tut> git clone https://github.com/sudeep9/unitz.git
Cloning into 'unitz'...
remote: Counting objects: 20, done.
remote: Compressing objects: 100% (16/16), done.
remote: Total 20 (delta 0), reused 17 (delta 0)
Unpacking objects: 100% (20/20), done.
Checking connectivity... done.
sj:/Users/sudeepjathar/lab/unitz_tut> ll
total 0

sj:/Users/sudeepjathar/lab/unitz_tut> cd unitz/
sj:/Users/sudeepjathar/lab/unitz_tut/unitz> source setenv_unitz
sj:/Users/sudeepjathar/lab/unitz_tut/unitz> unitz
Usage: unitz <command> [args]
<command>: The command which needs to run.
[args]: Zero or more args. This varies according commands

Need more details? help commands take arguments, run: unitz help help
```

For this tutorial, we will develop a flow which will parse a file containing integers and sum it. All the units for this tutorial will be developed in `tut_units.py` and its configuration file will be `tut_config.yml`.

We will develop the following units:

1. Unit to parse the file into a list of integers
2. Unit to sum the list of integers

### Units to parse the file and sum the integers

Here is the code for the two units:

```python
#tut_units.py
from unitz import unit, done

@unit('Parse file newline')
def parse_file_newline(filename):
    o_parsed_ints = []
    with open(filename) as f:
        for line in f:
            o_parsed_ints.append(int(line))
            
    return done()
    
@unit('Sum integer list')
def sum_integer_list(int_list):
    o_sum = 0
    for n in int_list:
        o_sum += n
    print 'Sum =', o_sum
    
    return done()
```

A little bit about `units`:

* Every unit is a simple stateless python function. 
* The `*args, **kargs` as parameters are not supported right now. 
* A unit should return using `return done()` function. 
* If something goes wrong in the unit one can do `return done(False)` which indicates failure.
* All the variables starting with `o_` are captured (which will be elaborated below)

Lets configure our flow in a YAML file (indentation is important):

```yaml
include: unitz
unit_modules: [tut_units]

flows:
    sum_ints:
        Parse file newline:
            filename: input.dat
        Sum integer list:
            +int_list: parsed_ints
```

Description of the config file:

* The `include: unitz` means that we are including all the flows and units defined in `unitz.yml`, which is shipped with the framework.
* The `unit_modules: [tut_units]` means that we intend to use the units defined in the module `tut_units.py`.
* `sum_ints` is the name of the flow
* `Parse file newline` & `Sum integer list` are units that we defined. 
* `filename` is the argument to `Parse file newline`. Similarly is the `+int_list`.
* Note the leading `+` in `+int_list`. This tells that before executing `Sum integer list` set the value of `int_list` with the value stored in `parsed_ints`. Where did `parsed_ints` came from? Remember `o_parsed_ints` in the unit `Parse file newline`?. Any variable starting with `o_` is exported to the framework after stripping it. Here we introduce the term `chaining`. We chain the two units using the leading `+` mechanism. 

The `input.dat` has the following content:

```shell
~/lab/unitz  yaml ✗
▶ cat input.dat
2
3
4
```

Lets run it:

```shell
~/lab/unitz  yaml ✗                                                                                       
▶ unitz run tut_config sum_ints
Parse file newline .............................................................. start
Parse file newline .............................................................. ok

Sum integer list ................................................................ start
Sum = 9
Sum integer list ................................................................ ok
```

One problem is that the input filename `input.dat` is hardcoded. What if give the input filename as argument to the flow? For this unitz ships a basic command line args parser unit `cli_args_positional`. Lets use it in our flow:

```yaml
include: unitz
unit_modules: [tut_units]

flows:
    sum_ints:
        - cli_args_positional:
            arglist: [filename]
        - Parse file newline:
            +filename: input_filename
        - Sum integer list:
            +int_list: parsed_ints
```

The `cli_args_positional` unit, as the name suggest handles only positional args. The `arglist` params indicate the list and count of the params the flow will accept. This unit converts any arg listed in the list say `xyz` into `input_xyz` i.e. it adds the prefix `input_`. 

This `input_filename` is what gets used to set `filename` in `Parse file newline` __before__ the execution (remember the leading `+`?)

Here is when executed:

```shell
~/lab/unitz  yaml ✗
▶ unitz run tut_config sum_ints input.dat
cli_args_positional ............................................................. start
cli_args_positional ............................................................. ok

Parse file newline .............................................................. start
Parse file newline .............................................................. ok

Sum integer list ................................................................ start
Sum = 9
Sum integer list ................................................................ ok
```


### Listing available flows

Now that we have added flows lets list them:

```shell
~/lab/unitz  yaml ✗
▶ unitz listf tut_config
 1. sum_ints
```

The `listf <config>` command lists flows in `<config>` and flows from inherited configuration.
