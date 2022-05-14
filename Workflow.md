# Overview

A workflow, internally represented with `Pipeline` class, is composed of:

- a series of pipeline stages (`PipelineStage`)
- meta data for the excution of pipeline stages, e.g. parameters for initialization, error handling method, etc.

Every pipeline stage will be executed *twice*, but in different context and manner.

For the first run or the _Map_ phase, every pipeline stage accepts the `Paragraph` object from last stage (or from the initialization parameters), calling `resolve` method of the stage, therefore yielding correspondent results (single or multiple `Paragraph` objects, or `None` if the workflow should be interrupted for the input). The stage could also decide which stage should be the next one to execute.

For the second run or the _Reduce_ phase, every pipeline stage will be called on `summarize` method, with the result from last stage's `summarize` (or None for the first one). The last returned value of `summarize` will be used as the output of the whole workflow.

There could be different strategy on how to handling with `Paragraph` objects in `resolve` method, as well as on how to make use of results from `summarize` method. These are defined in pipeline stages respectively.






