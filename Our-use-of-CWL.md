These notes are a work in progress! They reflect our use of CWL and other ways of using it may be equally valid.

# Overview
CWL specifies tools which are linked into workflows. A tool is a single step which takes inputs, does some processing, and produces outputs. A workflow is a series of steps. Workflows can be built from sub-workflows. There can be branching and 'scattering' meaning apply the same tool in parallel to a set of inputs.

## Running a script or program in a CWL tool.
The individual steps (tools) run in Docker containers. It is important for reliability and reproducibility that we use well defined containers. 

## Guidelines for docker images
1. Images need to be tagged and in CWL referenced by their tags. Tagged docker images should always refer to the same image on docker hub.
2. Docker images need to be of minimal size - normally this involves making sure all `RUN` commands that should be cached are squashed into one command, and unneeded things are removed from docker images. Using alpine linux is good as a base image for docker images - it is smaller than all other bases and should be used when possible (it sometimes cannot be, as it can have problems (e.g. no correct `glibc`, a problem in building the gatk image))

To fulfil these requirements, it is best to either make our own docker image using the [mercury docker hub](https://hub.docker.com/u/mercury/) account or use a top level docker image (e.g. openjdk, alpine, bash, python ...)

## Granularity of docker images

If a tool involves invoking a shell script calling a function from samtools, bcftools or similar and doing some processing, a generic docker image for the correct version of samtools or bcftools can be used, and the script read in as an input file (as documented [here](https://doc.arvados.org/user/cwl/cwl-style.html))

If there are more dependencies, such as R packages or Python packages we create a new docker image that includes the script and all dependencies, and it is automatically uploaded to mercury.

There are examples of both methods in our CWL codebase.

## Secondary files 
Sometimes, CWL tools take a file, where another file needs to be included (e.g. an index or dict file). CWL has a way to specify in inputs that a file should be included with other files using the secondaryFiles attribute e.g.:
```yaml
library_cram:
  class: File
  path: ./cwl-example-data/chr22_cwl_test_1.cram
  secondaryFiles:
    - class: File
      path: ./cwl-example-data/chr22_cwl_test_1.cram.crai
```
If the secondary file that you want is generated in another step, you need to use javascript to patch the CWL data structure describing the file. This has been implemented as a CWL tool in the [combine_files](https://github.com/wtsi-hgi/arvados-pipelines/blob/449cd07a411823d2af8a87106d769a911712cfe9/cwl/expression-tools/combine_files.cwl) CWL tool, in arvados-pipelines e.g. (in [cram_get_fasta.cwl](https://github.com/wtsi-hgi/arvados-pipelines/blob/master/cwl/workflows/cram-get-fasta.cwl)):
```cwl
  - id: samtools_fastaref
    run: ../tools/samtools/samtools-fastaref.cwl
    in:
      ref_path_dir: samtools_seq_cache_populate/ref_cache
      output_file_name:
        default: "reference.fa"
      input: input_cram
    out: [reference_fasta]

  - id: samtools_faidx
    run: ../tools/samtools/samtools-faidx.cwl
    in:
      fasta: samtools_fastaref/reference_fasta
    out: [fasta_index]

  - id: samtools_dict
    run: ../tools/samtools/samtools-dict.cwl
    in:
      output:
        default: "reference.dict"
      fasta: samtools_fastaref/reference_fasta
    out: [fasta_dict]

  - id: combine_reference_files
    in:
      main_file: samtools_fastaref/reference_fasta
      secondary_files:
        - samtools_faidx/fasta_index
        - samtools_dict/fasta_dict
    out:
      [file_with_secondary_files]
    run: ../expression-tools/combine_files.cwl
```

CWL also has a way to verify that a file has secondary files in inputs and outputs from a tool/workflow (look (here)[http://www.commonwl.org/v1.0/Workflow.html#WorkflowOutputParameter]. This does not move the secondary file around with the input, but verifies that a secondary file exists with the input.

## Writing output to files
### If the script in the tool outputs to stdout, there is syntax to write it to a file.
**Example**, where there was an input called outputfile (the file to write) and an output called stats:

```
 stdout: $(inputs.outputfile)
     
 outputs:
  stats:
    type: stdout 
```
 

### If the script writes to a file


## Configuring visual studio code for CWL
- Install YAML syntax support (e.g. https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml)
- Configure vscode to associate cwl files with a yaml editor. To do this, open the command pallet (<kbd>ctrl/cmd-shift-p</kbd>),  type in `Open user settings` and add the following to the user settings file:
```json
    "files.associations": {
        "*.cwl": "yaml"
    }
```
- To add a task to validate a CWL file on save, add https://gist.github.com/ThomasHickman/8e0345d410383f7c0c5d895c9efe6c72 to `<PROJECT_DIR>/vscode/tasks`. You can also configure to run this on save by adding the following to keybindings.json (Command Pallet > Open Keyboard Shortcuts file):
```json
{
    "key": "cmd+s",
    "command": "workbench.action.tasks.build",
    "when": "editorTextFocus && editorLangId == 'yaml'"
}
```
