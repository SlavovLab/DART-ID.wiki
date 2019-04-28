Occassionally STAN will fail to align the provided data. You might receive one such error:

```
2019-04-25 12:35:46,085 [MainThread  ] [INFO ]  Starting STAN Model | Attempt #5 ...
Initial log joint probability = -111036
    Iter      log prob        ||dx||      ||grad||       alpha      alpha0  # evals  Notes 
     199      -54064.8    0.00561927        235166           1           1      229   
    Iter      log prob        ||dx||      ||grad||       alpha      alpha0  # evals  Notes 
     399      -46683.4   0.000544237        124601           1           1      449   
...  
    Iter      log prob        ||dx||      ||grad||       alpha      alpha0  # evals  Notes 
    1199      -37811.2   0.000270716        132345       0.633       0.633     1323   
    Iter      log prob        ||dx||      ||grad||       alpha      alpha0  # evals  Notes 
    1347      -37155.5   3.93188e-05        313106       1e-12       0.001     1566  LS failed, Hessian reset 
Error evaluating model log probability: Non-finite function evaluation.

Optimization terminated with error: 
  Line search failed to achieve a sufficient decrease, no more progress can be made
2019-04-25 12:40:59,165 [MainThread  ] [ERROR]  Something went wrong after call_sampler.
2019-04-25 12:40:59,188 [MainThread  ] [ERROR]  Maximum number of tries exceeded for STAN. Please re-run process or choose different parameters.
```

One potential cause for this error is prematurely getting stuck at a local minima in the optimization space. To prevent this, reduce the number of initial value iterations (```prior_iters``` in the config file), or artificially induce error in the initial values by randomly distorting retention times (```rt_distortion``` in the config file).

Some times errors can be caused by STAN starting in a bad place in the optimization space. If you think this is the problem, simply increase ```stan_attempts``` and hope that you get a lucky seed one attempt.

Finally, one solution that we have found works well is to increase experiment-specific variance by including more experiments -- try even including LC-MS/MS experiments with different conditions (different C18 column, different pump, run months apart, etc.). Adding more variance in this dimension increases the success rate, in our experience.

## It still doesn't work

If you've tried the above and still have issues, then you can run STAN standalone and interpret its debugging output. Since the python interface to STAN ```pystan``` does not support such intermediate outputs, we have to run the standalone version of stan [```cmdstan```](https://mc-stan.org/users/interfaces/cmdstan). See [this getting started document](https://github.com/stan-dev/cmdstan/wiki/Getting-Started-with-CmdStan) to install ```cmdstan```. 

In your ```DART-ID``` configuration file, set ```save_stan_input``` to true. Run your alignment normally, and in your output folder you should find the ```stan_input.json``` and ```stan_init_list.json``` files that are now generated and saved before alignment begins.

Clone the ```cmdstan``` repository (see above getting started link), and our DART-ID repository. Build our model by running:

```bash
cd /path/to/cmdstan
make /path/to/DART-ID/dart_id/models/fit_RT3e
```

Now run our compiled model:

```bash
./fit_RT3e optimize iters=20000 save_iterations=1 init='/path/to/stan_init_list.json' data file='/path/to/stan_input.json' output file='output.csv' diagnostic_file='diagnostic.txt'
```
In ```output.csv``` each line of the file corresponds to an iteration, and the columns are the number of parameters. For large alignments this file can be several gigabytes big so we don't recommend trying to open those in R or Excel. Instead extract parameters from each iteration by using the ```tail``` or ```sed``` commands:

```bash
# extract last line (parameters from last iteration, before crash)
tail -n 1 output.csv > output_last_line.csv

# extract range of lines (parameters from range of iterations)
# see: https://stackoverflow.com/q/83329
sed -n '16224,16482p;16483q' output.csv > output_16224_16482.csv
```

If you find a reason why our model is failing to align experiments, please contact the authors! We are actively looking to improve the robustness of our model and welcome any and all feedback.
