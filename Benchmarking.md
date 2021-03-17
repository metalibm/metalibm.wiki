Metalibm's soft_coverage_test can be used to benchmark any libm:

```
python3  ./valid/soft_coverage_test.py --report-only --output report.libm.html --select libm_exp,libm_expf \
                                       --bench-test-number 10000  --error-eval  --gen-reference perf.libm.ref \
                                       --scalar-targets generic  --libm <path of specific libm.so/libm.a> \
                                       --vector-targets "" --reference perf.libm.ref
```

The list of functions to be executed is transmitted through the `--select` command option. It expect a ',' separated list of regular expression and will execute any test whose tag or title matches any of the regex.
To bench the standard function from libm, the function name must be prefixed by "libm_", e.g. "libm_cosf".

The libm can be specified through the `--libm` command line options (by default the bench will try to link to the default system libm by providing `-lm` to the compiler).