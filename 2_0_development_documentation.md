# Development documentation

#### Development documentation for environment, running, and building:

1. [Environment](https://github.com/NTNUFrokostklubben/SKAVL/wiki/2_1_environment)
2. [Running](https://github.com/NTNUFrokostklubben/SKAVL/wiki/2_2_running)
3. [Building](https://github.com/NTNUFrokostklubben/SKAVL/wiki/2_3_building)


Documentation for the latest main branch release will be available on the gh-pages. To generate local docs, use the pdoc package with the command.
```
pdoc src/ !src.skavl_proto -o docs/_build
```
https://ntnufrokostklubben.github.io/anomaly-detection-module/