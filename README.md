# logger

In order to use `logger` service in your backkit app, kindly install on of the following loggers:

- https://github.com/backkit/winston

They will alias themselves as `logger` service

Register the selected provider in `services/logger.js` so other Backkit modules can resolve it as `logger`. The modern Winston provider constructs a separate logger per app. Use `LOG_LEVEL` and `LOG_FORMAT` to select the level and JSON or flat output.
