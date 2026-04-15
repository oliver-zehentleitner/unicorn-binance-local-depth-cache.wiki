## URLs
Conda-Forge feedstock: https://github.com/conda-forge/unicorn-binance-local-depth-cache-feedstock

## Create and distribute releases
1. `python3 dev/set_version.py X.X.X`
2. Remove ".dev" in manager.py
3. `./dev/sphinx/create_docs.sh`
4. Commit
5. GitHub Actions:
- https://github.com/oliver-zehentleitner/unicorn-binance-local-depth-cache/actions/workflows/build_wheels.yml
- https://github.com/oliver-zehentleitner/unicorn-binance-local-depth-cache/actions/workflows/build_conda.yml
6. Add ".dev" in manager.py
