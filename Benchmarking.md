Metalibm's soft_coverage_test can be used to benchmark any libm:

`python3  ./valid/soft_coverage_test.py --report-only --output report.libm.html --select libm_exp,libm_expf --bench-test-number 10000  --error-eval  --gen-reference perf.libm.ref --scalar-targets generic  --libm <path of specific libm.so/libm.a> --vector-targets "" --debug --reference perf.libm.ref`