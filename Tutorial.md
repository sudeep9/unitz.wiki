For tutorial you will need Pyhton 2.7.X installed.

### Unitz installation

Clone the repository

```shell
sj:/Users/sudeepjathar/lab/unitz_tut> git clone --depth=1 https://github.com/sudeep9/unitz.git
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
sj:/Users/sudeepjathar/lab/unitz_tut/unitz> cd ..
sj:/Users/sudeepjathar/lab/unitz_tut> unitz
Usage: unitz <command> [args]
<command>: The command which needs to run.
[args]: Zero or more args. This varies according commands

Need more details? help commands take arguments, run: unitz help help
```

We will start of developing a basic unit and will keep evolving it to highlight different features

### Unit to add two numbers

Lets start writing in `math_units.py` (ensure to give this file executable permissions)

```python
from unitz import unit, done
```

We imported unit & done which will be needed. This is what you typically will always import for writing units.
Lets add the unit
```python
from unitz import unit, done

@unit('add_numbers')
def add(num1, num2):
    o_result = num1 + num2
    print "{0} + {1} = {2}".format(num1, num2, o_result)
    return done()
```

The `@unit` is a decorator which converts a python function into a unit. Simple positional & keyword args are also allowed. Ideally a unit should have clear input and output. We capture the result in output variable `o_result`. The values of variables starting with `o_` available after the unit is executed. 

The `add_numbers` is the unit name which is what others will use. They will never know or use the function name `add`. We return the function by calling `done()`. This function actually captures the output variables. The return value of `done()` is boolean; True for success and False is failure. If a unit wants to return a failure then call `done(False)`. 

Its optional i.e. if you do not wish to capture anything do not call it. In that case the return value of the unit will be `None` which is treated as success.


### Writing math flow

We will now make use of the unit developed above. Lets start writing in `math_config.py`:

```python
from unitzcore import *
```

Configurations in unitz are nothing but python files. Here we import everything from unitzcore which is a inbuilt configuration. The unitzcore defines some dictionaries and flows which will be used in this tutorial later. At this point all the units of unitzcore are available in `math_config.py`. You can see them using the command as below:

```shell
sj:/Users/sudeepjathar/lab/unitz_tut> unitz listu math_config
 1. dummy
 2. print_ctx
 3. delete_ctx
 4. run_parallel
```

The `unitz listu <config>` command lists all units in `<config>` + anything which it inherits.
We have not added anything in our config yet we some units ... these are from unitzcore. Lets add math units in `math_config.py` and try `listu`.

```shell
sj:/Users/sudeepjathar/lab/unitz_tut> unitz listu math_config
 1. dummy
 2. print_ctx
 3. delete_ctx
 4. run_parallel
 5. add_numbers
```

We got our `add_numbers`. 

### Adding a flow

Lets use the unit in a flow in math_config.py:

```python
from unitzcore import *

unit_modules.append('math_units')

flows['add'] = {
}
```

We started adding flow called `add`. `flows` is a dictionary defined in unitzcore. Lets add instances:

```python
from unitzcore import *

unit_modules.append('math_units')

flows['add'] = {
    'instances' : {
         'Addition #1' : {
              'unit' : 'add_numbers',
              'num1' : 3,
              'num2' : 2
         }
    }
}
```

We define instances in `instances` which is a dictionary. We defined instance with name `Addition #1`. This is a free text and its just used to name the instance. The `unit` is the name of the unit that we developed in `math_units.py` and `num1 and num2` are params. These should be same as the ones defined while writing the unit.  

Why do we have instances? We want to have a way to repeatedly call a unit in the same flow. Since each invocation will have its own parameters we need to separate them and hence the instances.

Now we add `order` in which instances will be executed:

```python
from unitzcore import *

unit_modules.append('math_units')

flows['add'] = {
    'order' : ['Addition #1'],
    'instances' : {
         'Addition #1' : {
              'unit' : 'add_numbers',
              'num1' : 3,
              'num2' : 2
         }
    }
}
```

The `'order' : ['Addition #1']` is a list and the elements should be present in `instances`. So far we only have one instance but our flow is complete.

### Listing available flows

Now that we have added flows lets list them:

```shell
sj:/Users/sudeepjathar/lab/unitz_tut> unitz listf math_config
 1. add
```

The `listf <config>` command lists flows in `<config>` and flows from inherited configuration.


### Running a flow

```shell
sj:/Users/sudeepjathar/lab/unitz_tut> unitz run math_config add
Addition #1 ..................................................................... start
3 + 2 = 6
Addition #1 ..................................................................... ok
```

The command format is `unitz run <config> <flow name> [flow args]`. 

### Chaining

We added 3 + 2 .. lets try generating fibonacci series using same unit. For this we will add a flow 'fibo' in `math_config.py`:

```python
flows['fibo'] = {
    'order' : ['A1', 'A2', 'A2', 'A2', 'A2', 'A2', 'A2'],
    'instances' : {
         'A1' : {
              'unit' : 'add_numbers',
              'num1' : 0,
              'num2' : 1,
              'num1+' : 'num2',
         },
         'A2' : {
              'unit' : 'add_numbers',
              '+num2' : 'result',
              'num1+' : 'num2',
         },
    }
}
```

Lets run it:

```shell
sj:/Users/sudeepjathar/lab/unitz_tut> unitz run math_config fibo
A1 .............................................................................. start
0 + 1 = 1
A1 .............................................................................. ok
A2 .............................................................................. start
1 + 1 = 2
A2 .............................................................................. ok
A2 .............................................................................. start
1 + 2 = 3
A2 .............................................................................. ok
A2 .............................................................................. start
2 + 3 = 5
A2 .............................................................................. ok
A2 .............................................................................. start
3 + 5 = 8
A2 .............................................................................. ok
A2 .............................................................................. start
5 + 8 = 13
A2 .............................................................................. ok
A2 .............................................................................. start
8 + 13 = 21
A2 .............................................................................. ok
```

Ok, the initial 0,1 are missing in the sequence, but you get the idea. We just took simple add unit and converted into fibonacci sequence ... so how did it happen? Its a feature called chaining. Lets look at it piece by piece:

```python
         'A1' : {
              'unit' : 'add_numbers',
              'num1' : 0,
              'num2' : 1,
              'num1+' : 'num2',
         },
```
What it says is that 'execute unit add_numbers with num1 & num2 as params and after execution set the value of num1 as num2'. This 'after' part is specified with `num1+' : 'num2',`. The trailing `+` sign indicates that assignment needs to be done after the execution. Before execution the values were num1 = 0, num2 = 1. During execution o_result = 1, num1 = 0 and num2 = 1. Now that unit is executed ... we copy num1 = num2 and hence num1 = 1 and num2 = 1 and o_result is still 1.

Now we execute 'A2': 

```python
         'A2' : {
              'unit' : 'add_numbers',
              '+num2' : 'result',
              'num1+' : 'num2',
         },
```

Now, here action takes place both points i.e. before and after the execution. So what do have now from previous instance? num1 = 1, num2 = 1 and o_result = 1. Since `'+num2' : 'result',` has leading `+` sign we copy num2 = result. result here is nothing but 'o_result'. So just before executing we now have num1 = 1 (unchanged from A1 instance), num2 = 1 (after copying) and result = 1 (unchanged from A1).

Now we execute the unit and after it executes we have num1 = 1, num2 = 1 and o_result = 2. Since `'num1+' : 'num2',` has trailing '+' sign we execute after the unit execution. We now copy num1 = num2. So after this the values are: num1 = 1, num2 = 1 and result = 2.

Note the `'order' : ['A1', 'A2', 'A2', 'A2', 'A2', 'A2', 'A2']` ... we repeatedly call 'A2', the next 'A2' chains the previous 'A2' and hence the fibonacci sequence is generated.

Phew!! I hope this was clear!!
 