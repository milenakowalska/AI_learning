# Knowledge base, useful commands

## Activate virtual env in jupyter notebook

```
python3 -m venv venv
source venv/bin/activate
python -m pip install ipykernel
python -m ipykernel install --user --name my-project --display-name "Python (my-project)"
```

## `Annotated` in Python

`Annotated` adds extra information (metadata) to a type hint.

```
age: Annotated[int, "Must be positive"]
```

Python expects an `int`, but does not enforce the extra information.

## `Annotated` in LangGraph

```
import operator

class AgentState(TypedDict):
    messages: Annotated[list[AnyMessage], operator.add]
```

When `StateGraph(AgentState)` is created, LangGraph reads the metadata and registers `operator.add` as a **reducer**.

When the state is updated, it combines old and new messages instead of replacing them.

```
["Hello"] + ["Hi"]  # ["Hello", "Hi"]
```

Without `operator.add`, new messages would replace old ones.