---
layout: single
title: "NeMo Quick Start"
permalink: /quick-start-nemo/
classes: wide
sidebar:
  nav: "usemenu"
---

{% include e4s-page-actions.html %}

This page shows a NeMo workflow in the E4S 26.11 CUDA container. The examples here are intended to be run inside the Docker image shown below.

```bash
docker run --gpus all -it --rm \
  --entrypoint bash \
  -v "$PWD:/work" \
  -w /work \
  ecpe4s/e4s-cuda:26.11
```

## 1. Verify the NeMo packages

The container includes the NeMo packages used by this workflow: `megatron.core`, `megatron.bridge`, and `nemo_run`.

A quick import check:

```bash
python3 - <<'PY'
import megatron.core
import nemo_evaluator
import nemo.lens
import nemo_run
import transformer_engine
print('megatron.core import OK')
print('nemo_evaluator import OK:', getattr(nemo_evaluator, '__version__', 'OK'))
print('nemo.lens import OK:', getattr(nemo.lens, '__version__', 'OK'))
print('nemo_run import OK:', getattr(nemo_run, '__version__', 'OK'))
print('transformer_engine import OK:', getattr(transformer_engine, '__version__', 'OK'))
PY
```
##########################
NOTE: nemo_run fails, installed incorrectly for 26.11 cuda containers. Fix this!

Traceback (most recent call last):
  File "<stdin>", line 4, in <module>
  File "/opt/python/pkgs/python/lib/python3.12/site-packages/nemo_run/__init__.py", line 20, in <module>
    from nemo_run import cli
  File "/opt/python/pkgs/python/lib/python3.12/site-packages/nemo_run/cli/__init__.py", line 16, in <module>
    from nemo_run.cli.api import (
  File "/opt/python/pkgs/python/lib/python3.12/site-packages/nemo_run/cli/api.py", line 62, in <module>
    from nemo_run.cli import experiment as experiment_cli
  File "/opt/python/pkgs/python/lib/python3.12/site-packages/nemo_run/cli/experiment.py", line 21, in <module>
    from nemo_run.run.experiment import Experiment
  File "/opt/python/pkgs/python/lib/python3.12/site-packages/nemo_run/run/experiment.py", line 52, in <module>
    from nemo_run.core.execution.base import Executor
  File "/opt/python/pkgs/python/lib/python3.12/site-packages/nemo_run/core/execution/__init__.py", line 18, in <module>
    from nemo_run.core.execution.lepton import LeptonExecutor
  File "/opt/python/pkgs/python/lib/python3.12/site-packages/nemo_run/core/execution/lepton.py", line 30, in <module>
    from leptonai.api.v1.types.affinity import LeptonResourceAffinity
ModuleNotFoundError: No module named 'leptonai.api.v1'

############################

This confirms the NeMo stack is available for use inside the container.

## 2. Run a local NeMo-Run experiment

Create a small task and launch it locally with `nemo_run`:

```bash
cat > nemo_run_demo.py <<'PY'
import nemo_run as run

task = run.Script(
  inline="echo 'NeMo-Run experiment completed successfully.'"
)

with run.Experiment('e4s-quick-start') as experiment:
  experiment.add(task, executor=run.LocalExecutor(), name='hello')
  experiment.run(detach=False)
PY
python3 nemo_run_demo.py
```

The command should print `NeMo-Run experiment completed successfully.`.

## 3. Typical next steps

After the container is running, you can:

- use `nemo_run` to launch experiments,
- and adapt the same pattern to your own training or evaluation scripts.

For additional container guidance, see [E4S Container Installation](/container-installation/) and [E4S Container Launch](/container-launch/).
