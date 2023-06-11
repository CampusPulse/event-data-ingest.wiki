Once you have [set up your development environment](https://github.com/rit-hc-website/data-ingest/wiki/Development-environment-setup), you are ready to run the tool!

## Running `vaccine-feed-ingest`

You can enter the poetry `venv` with the `poetry shell` command, or prefix each command
with `poetry run`. If that sentence doesn't make sense to you - don't worry - just use `poetry run` at the start of each command!

```sh
poetry run vaccine-feed-ingest <fetch|parse|normalize> <site>
```

### Example Commands

- List all available sites:

    ```sh
    poetry run vaccine-feed-ingest available-sites
    ```

- Run fetch for just one site:

    ```sh
    poetry run vaccine-feed-ingest fetch ca/sf_gov
    ```

- Run fetch for all sites in CA:

    ```sh
    poetry run vaccine-feed-ingest fetch --state=ca
    ```

- Run all stages for all sites:

    ```sh
    poetry run vaccine-feed-ingest all-stages
    ```

- Run all stages for two sites:

    ```sh
    poetry run vaccine-feed-ingest all-stages ca/sf_gov us/vaccinespotter_org