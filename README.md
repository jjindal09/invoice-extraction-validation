# Invoice extraction validation

An original synthetic finance-document extraction experiment separating valid structured data from independently validated business facts. The evaluation compares strict labels with alias-aware parsing across 24 authored fixtures; decision matches improve from 18/24 to 24/24, with zero false accepts in the synthetic tests. This is not a production or independent benchmark.

## Reproduce

Python 3.10+ and the standard library for offline evaluation.

```bash
python invoice_lab.py --test
python invoice_lab.py --evaluate > results.json
```

Six offline tests passed in the published experiment. Do not execute the optional live API example unless explicitly choosing to send synthetic input with your own credentials and incur model charges. No live model call was used for these results. No client data or production credentials are included.

Source, design and limitations: [Valid JSON is not financial truth](https://jayantjindal.com/articles/deep-invoice-validation).

This portfolio reference implementation is provided for viewing and evaluation; no additional reuse license is granted here.
