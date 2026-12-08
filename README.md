# TRMNL Countdown

A configurable countdown plugin for TRMNL e-paper displays.

## Features

- Recurring annual countdowns or one-time dated events
- Custom event names
- Exact days remaining
- Weeks and remaining days
- Event date display
- Cycle progress bar on full and half layouts
- Today and past-event states
- Layouts for full, horizontal half, vertical half, and quadrant screens

## Configuration

Configure the countdown from the plugin settings:

| Setting         | Description                                                           | Example     |
| --------------- | --------------------------------------------------------------------- | ----------- |
| Event name      | Name shown on the display                                             | `Christmas` |
| Countdown month | Month of the recurring or one-time event                              | `December`  |
| Countdown day   | Day of the month                                                      | `25`        |
| Target year     | Optional year for a one-time event; leave blank for annual recurrence | Blank       |

The included local preview values are configured in [.trmnlp.yml](.trmnlp.yml).

## Preview

Here are some example images of how the plugin looks:

Full:

![!Full](.github/assets/full.png)

Half horizontal:

![!Half Horizontal](.github/assets/half-horizontal.png)

Half vertical:

![Half Vertical](.github/assets/half-vertical.png)

Quadrant:

![!Quadrant](.github/assets/quadrant.png)

## Previewing Locally

This project uses `trmnlp`.

Build the generated preview HTML:

```shell
trmnlp build
```

Start the local preview server:

```shell
trmnlp serve
```

The server watches the project and updates when files in `src/` or `.trmnlp.yml` change.

The demo images in `.github/assets/` are regenerated and committed automatically when
`src/` or `.trmnlp.yml` changes. You can also run the **Update demo images** workflow
manually from the repository's Actions tab.

## Linting

Check the plugin templates against TRMNL best practices:

```shell
trmnlp lint
```

## Project Layout

- `src/settings.yml` - Plugin metadata and custom field definitions
- `src/shared.liquid` - Shared date calculations and countdown variables
- `src/full.liquid` - Full-screen layout
- `src/half_horizontal.liquid` - Horizontal half layout
- `src/half_vertical.liquid` - Vertical half layout
- `src/quadrant.liquid` - Quadrant layout
- `.trmnlp.yml` - Local preview configuration and example values

## Deployment

Use the TRMNL CLI (`trmnlp`) to authenticate and push the plugin:

```shell
trmnlp login
trmnlp push
```
