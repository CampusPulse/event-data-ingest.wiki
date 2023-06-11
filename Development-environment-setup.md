To get started helping out, you need to set up the `vaccine-feed-ingest` cli. From there, you'll be able to start writing scraper [pipeline stages](https://github.com/rit-hc-website/data-ingest/wiki/Runner-pipeline-stages). To date, we've built pipeline stages in `bash` and `python`, but aren't dogmatic about it.

## Quick Setup on macOS

1. Clone the repository:
    
   ```sh
   git clone https://github.com/rit-hc-website/data-ingest
   ```

1.  Navigate to your git checkout
    
    ```sh
    cd vaccine-feed-ingest
    ```

1.  Run the setup script:

    ```sh
    bash ./setup.sh
    ```

1. Test your installation!

    ```sh
    poetry run vaccine-feed-ingest --help
    ```

1. Head on over to [running `vaccine-feed-ingest`](https://github.com/rit-hc-website/data-ingest/wiki/Run-vaccine-feed-ingest).

## Advanced / Manual setup

If you'd prefer to run commands by hand or are running Linux (or WSL), [check out the advanced setup instructions](https://github.com/rit-hc-website/data-ingest/wiki/Manual-Development-environment-setup)
