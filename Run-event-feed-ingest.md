Once you have [set up your development environment](https://github.com/CampusPulse/data-ingest/wiki/Development-environment-setup), you are ready to run the tool!

## Running `event-feed-ingest`

You can enter the poetry `venv` with the `poetry shell` command, or prefix each command
with `poetry run`. If that sentence doesn't make sense to you - don't worry - just use `poetry run` at the start of each command!

```sh
poetry run event-data-ingest <fetch|parse|normalize> <site>
```

### Example Commands

- List all available sites:

    ```sh
    poetry run event-data-ingest available-sites
    ```

- Run fetch for just one source:

    ```sh
    poetry run event-data-ingest fetch rit/athletics
    ```

- Run fetch for all sources in one group (the state flag is named that way for legacy reasons and may or may not be changed later):

    ```sh
    poetry run event-data-ingest fetch --state=rit
    ```

- Run all stages for all sites:

    ```she
    poetry run event-data-ingest all-stages
    ```

- Run all stages for two sites:

    ```sh
    poetry run event-data-ingest all-stages rit/athletics rit/events