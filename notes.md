# Knowledge base, useful commands

## Activate virtual env in jupyter notebook

```
python3 -m venv venv
source venv/bin/activate
python -m pip install ipykernel
python -m ipykernel install --user --name my-project --display-name "Python (my-project)"
```

