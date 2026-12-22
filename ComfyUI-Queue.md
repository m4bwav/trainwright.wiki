When the computer that trains also runs ComfyUI, the two fight over the card. The node `TrainwrightJob` puts a training run on ComfyUI's own queue: it waits until the renders before it are done, and renders queued later wait for it.

## Install

1. Copy the folder [`skills/trainwright/comfyui/trainwright_nodes`](https://github.com/m4bwav/trainwright/tree/main/skills/trainwright/comfyui/trainwright_nodes) into ComfyUI's `custom_nodes`.
2. Restart ComfyUI while its queue is empty.

The node shows up as "trainwright job (runs a training recipe)".

## Write a job file

A job file lists the commands to run, one step after the other. Let the step call `tw.py run`, so that the gates and the record stay in place:

```json
{
  "name": "my-style",
  "log": "D:/training/my-style.job.log",
  "steps": [
    {
      "cwd": "D:/training",
      "cmd": ["python", "D:/tools/trainwright/skills/trainwright/scripts/tw.py", "run", "my-style.recipe.json", "my-style.ai-toolkit.yaml"]
    }
  ]
}
```

`env` in a step adds environment variables. Without `log` the output goes beside the job file.

## Queue it

In ComfyUI, add the node and type the path of the job file. Or send this workflow to `/prompt`:

```json
{"prompt": {"1": {"class_type": "TrainwrightJob", "inputs": {"job_file": "D:/training/my-style.job.json"}}}}
```

The node unloads ComfyUI's models first, so the trainer gets the memory. A step that ends with an error fails the node and stops the job; the message names the step and the log.

## Which job files it accepts

A job file starts programs, and anyone who can reach ComfyUI's port can store a file through its upload routes. Since 0.6.0 the node therefore refuses:

- a file on a network share;
- a file inside ComfyUI's own folders, input, output, temp and user folder included;
- any file outside the folder named by `TRAINWRIGHT_JOBS`, when you set that variable for ComfyUI.

Set `TRAINWRIGHT_JOBS` when other people can reach your ComfyUI.
