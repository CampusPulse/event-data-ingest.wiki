`vaccine-feed-ingest`'s cli tool is written in Python, but you can contribute [pipeline stages](https://github.com/rit-hc-website/data-ingest/wiki/Runner-pipeline-stages) in most scripting languages. Currently we run `bash` and `python`, but are open to more!

To get started helping out, you first need to set up the `vaccine-feed-ingest` cli. 

These instructions assume you have configured `git` on your machine, have [cloned this repo](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository), and are working from the root directory of the repo (`cd vaccine-feed-ingest` after cloning).

Once you have set up your development environment, see [running `vaccine-feed-ingest`](https://github.com/rit-hc-website/data-ingest/wiki/Run-vaccine-feed-ingest).

## Setup for Mac

1. Install `homebrew` if you don't have it:

    ```sh
    /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
    ```

1. Install `python` version `3.9` or higher:

    ```sh
    brew install python@3.9
    ```

1. *(optional, recommended)* If you need multiple python versions then use `pyenv`:

    ```sh
    brew install pyenv
    pyenv install
    echo -e 'if command -v pyenv 1>/dev/null 2>&1; then\n  eval "$(pyenv init -)"\nfi' >> ~/.zshrc
    ```

    If you have an issue, see [pyenv's instructions](https://github.com/pyenv/pyenv#homebrew-on-macos) or skip this step.

1. Install `poetry`

    ```sh
    brew install poetry
    ```

1. Install app dependancies with extras for development:

    ```sh
    poetry install --extras lint
    ```
    
    Known problems and fixes: 

    - :warning: On some macs there may be an error with a dependency called `Fiona`. If you see something like:

    ```sh
     Complete output (2 lines):
     Failed to get options via gdal-config: [Errno 2] No such file or directory: 'gdal-config'
     A GDAL API version must be specified. Provide a path to gdal-config using a GDAL_CONFIG environment variable or use a GDAL_VERSION environment variable.
    ```

    Then install `gdal` with:

    ```sh
    brew install gdal
    ```

    And try `poetry install --extras lint` again!

    - :warning: When testing your installation (next step below), if you see an error like this about a dependency called `rtree`:

    ```
    AttributeError: dlsym(RTLD_DEFAULT, Error_GetLastErrorNum): symbol not found
    ```

    Then install `spatialindex` with:

    ```sh
    brew install spatialindex
    ```
    And try testing again!

1. Test your installation!

    ```sh
    poetry run vaccine-feed-ingest --help
    ```

1. *(optional, not recommended)* Install `gcloud` SDK:

    You do not need this unless you are developing against GCS. Google has [detailed instructions](https://cloud.google.com/sdk/docs/install) if you need them.

    In addition to this installation step, you will need to be granted access to our development GCP environment to use this. Most contributors will not need to do this.

    ```sh
    brew install --cask google-cloud-sdk
    gcloud init
    ```

## Setup for Ubuntu/Debian

1. Install required system deps:

    ```sh
    sudo apt-get install libbz2-dev liblzma-dev libreadline-dev libsqlite3-dev pdftohtml
    ```

1. Install `python` version `3.9` or higher:

    ```sh
    sudo apt-get install python3.9 python3-pip
    ```

1. *(optional, recommended)* If you need multiple python versions then use `pyenv`:

    ```sh
    curl https://pyenv.run | bash
    ```

    Add `pyenv` to `.bashrc`:

    ```sh
    export PATH="$HOME/.pyenv/bin:$PATH"
    eval "$(pyenv init -)"
    eval "$(pyenv virtualenv-init -)"
    ```

    Install project python version:

    ```sh
    pyenv install
    ```

1. Install `poetry`:

    ```sh
    curl -sSL https://raw.githubusercontent.com/python-poetry/poetry/master/install-poetry.py | python -
    ```

1. Add to `.bashrc`:

    ```sh
    export PATH="$HOME/.local/bin:$PATH"
    ```

1. Install app dependancies with extras for development:

    ```sh
    poetry install --extras lint
    ```

1. Test your installation!

    ```sh
    poetry run vaccine-feed-ingest --help
    ```

1. *(optional, not recommended)* Install `gcloud` SDK:

    You do not need this unless you are developing against GCS. Google has [detailed instructions](https://cloud.google.com/sdk/docs/install) if you need them.

    In addition to this installation step, you will need to be granted access to our development GCP environment to use this. Most contributors will not need to do this.

    ```sh
    curl https://sdk.cloud.google.com | bash
    gcloud init
    ```

## Setup for windows

[WSL](https://www.omgubuntu.co.uk/how-to-install-wsl2-on-windows-10) is probably your best bet

