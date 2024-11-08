_This the guide to follow if you'd like to contribute a new transpiler pass to be added to our official `UCCDefault1` transpiler.  
If you just want to implement a pass for your own testing, you can refer to the [Implementing the new pass in the codebase](https://github.com/unitaryfund/ucc/wiki/Contribute-a-new-transpiler-pass/_edit#implementing-the-new-pass-in-the-codebase) section after reviewing [The basics](https://github.com/unitaryfund/ucc/wiki/Contribute-a-new-transpiler-pass/#the-basics)._

Have you discovered a cool new way to do circuit optimization? A faster way to analyze gate commutation? Great!
We call these **transpiler passes**: methods that transform a quantum circuit into a logically equivalent circuit with fewer operations.

**Note**: You don't need to have invented the technique yourself; we strongly encourage implementing techniques from existing papers or porting them from other libraries. :]

### The basics
UCC currently bases its transpiler on the open-source [Qiskit transpiler module](https://docs.quantum.ibm.com/guides/transpile), which contains a whole library of passes. In [UCC](https://github.com/unitaryfund/ucc/tree/main/ucc/transpilers), we choose a subset of these, some modified and others unmodified from the original Qiskit code, and add a number of our own custom passes. The idea is to choose passes that are a "good default" for most problems in terms of runtime and gate reduction. 

You can check out [UCC defaults](https://github.com/unitaryfund/ucc/blob/main/ucc/transpilers/ucc_defaults.py) to see which passes are currently included. 

### Proposing a new pass
The first step (after you've ensured your pass is not already implemented in UCC) is to submit a Github issue using the [New Transpiler Pass template](https://github.com/unitaryfund/ucc/issues/new?assignees=&labels=&projects=&template=feature_request.md&title=). We ask you to provide a reference for the original technique and estimate the improvement it will bring in terms of gate reduction and runtime.  

We (the maintainers) will review your proposal and let you know if we think it's promising to pursue. Of course you're welcome to disagree and implement on your own and prove us wrong ;]

### Implementing and validating a protoype
1. Define test circuits which you will use to validate the technique. If you're not sure, you can start with our existing [UCC benchmarks](https://github.com/unitaryfund/ucc/blob/main/benchmarks/run_ucc_benchmarks.ipynb).
2. Implement a prototype of the transpiler pass -- a Jupyter notebook or Python script is fine. 
3. Validate that the technique performs as expected on the circuits you defined in step 1. If not, you may need to debug or re-examine your test circuits.
 
### Implementing the new pass in the codebase
If your technique is performing as expected, hooray! It's time to test it out in the codebase. 
1. Create a new development branch (if you haven't already) to work in: `git checkout -b new-branch-name`
2. Create a custom transpiler pass in the [transpiler_passes](https://github.com/unitaryfund/ucc/tree/main/ucc/transpiler_passes) directory. Because the UCC transpiler uses the same data structures Qiskit's, you can follow their [guide](https://docs.quantum.ibm.com/guides/custom-transpiler-pass) to implement a custom transpiler pass in UCC. Or if you are modifying an existing pass, make the edits in the corresponding Python file.
3. Add it to the [transpiler_passes/__init__.py](https://github.com/unitaryfund/ucc/blob/main/ucc/transpiler_passes/__init__.py)
4. Add it to the `[UCCDefault1](https://github.com/unitaryfund/ucc/blob/main/ucc/transpilers/ucc_defaults.py)` class. 
5. Add a [unit test](https://aws.amazon.com/what-is/unit-testing/) to make sure the code is functioning as you expect. Hint: you can use your test circuits from the previous stage and implement them in the [transpiler_passes/tests](https://github.com/unitaryfund/ucc/tree/main/ucc/transpiler_passes/tests) directory.
6. Run `pytest` in your terminal in the top level directory of ucc and ensure everything passes.

### Meeting the acceptance criteria
...to be added to [UCCDefault1](https://github.com/unitaryfund/ucc/blob/main/ucc/transpilers/ucc_defaults.py). At last, we must decide whether to include this new pass our our default compilation routine! 
1. Run our [UCC benchmarks](https://github.com/unitaryfund/ucc/blob/main/benchmarks/run_ucc_benchmarks.ipynb)
2. Analyze the performance of your pass:  
    a. What is the average reduction in compiled 2 qubit gate count?  
    b. What is the average reduction in runtime? (e.g. if the new technique replaces a slower one)
3. How does this pass play with other passes? Does it perform as expected? (e.g. if a pass does well on its own, but not with the other existing passes).
4. Load up [past UCC benchmark data](https://github.com/unitaryfund/ucc/blob/main/benchmarks/load_ucc_benchmarks.ipynb) and compare the performance with your new pass. Generally we are looking for passes that decrease gate count without significantly increasing runtime.

### Time to merge
If at the end of this process your new pass meets our acceptance criteria, congrats! 

1. Go ahead and submit a pull request for your development branch (be sure to clean up any extraneous notebooks or tests you used in development)
2. Resolve any merge conflicts with main
3. We (the maintainers) will review, possibly ask for revisions, and then merge your new pass in!
