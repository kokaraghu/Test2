Check the current weather for a given location.

## Usage

`/weather [location]`

- **location**: City name, zip code, or coordinates (e.g. `London`, `10001`, `48.8566,2.3522`). Defaults to auto-detecting location via IP if omitted.

## Instructions

Use the `wttr.in` service to fetch weather data. Run the following bash command, substituting `$LOCATION` with the user-provided location (URL-encode spaces as `+`). If no location was given, use an empty string to trigger auto-detection.

```bash
curl -s "https://wttr.in/$LOCATION?format=3"
```

For a more detailed forecast (current conditions + 3-day outlook), use:

```bash
curl -s "https://wttr.in/$LOCATION?format=v2"
```

### Steps

1. Parse the location argument from `$ARGUMENTS`. If empty, use `""` (auto-detect).
2. URL-encode spaces in the location string by replacing them with `+`.
3. Run the detailed forecast command above.
4. Display the result to the user in a readable format.
5. If the request fails (no network, unknown location), report the error clearly and suggest the user verify the location name.
